# Ephemeral CI/CD Runner Platform

## System architecture and design

| Status | Cloud | Workload |
| --- | --- | --- |
| Reference architecture | AWS | Multi-tenant, untrusted CI jobs with bursty demand |
**Design targets:** Up to 100,000 concurrent runner slots; 50x demand bursts; under 2 seconds to start a job when compatible warm capacity is available

> This document describes a design, not deployed infrastructure. It distinguishes warm-slot startup from provisioning new EC2 capacity: AWS cannot guarantee that a new EC2 instance starts in under two seconds or that Spot capacity is always available.

## 1. Executive summary

The platform accepts CI events, places jobs into regional queues, and runs each job inside a disposable Firecracker microVM on a hardened EC2 Nitro host. A pool of already-running hosts and pre-booted microVM snapshots provides the fast path. Diversified Spot capacity absorbs most burst demand; an On-Demand floor provides more predictable baseline capacity. Queue limits and tenant quotas protect the service when capacity is exhausted.

All cache traffic passes through a policy-enforcing broker. Untrusted and trusted jobs use disjoint cache trust domains; untrusted outputs are never promoted to trusted cache. MicroVMs receive short-lived job credentials, have no host credentials or instance metadata access, and are destroyed after each job.

## 2. Goals and non-goals

### Goals

- Safely run jobs from multiple tenants, including code from untrusted pull requests.
- Scale toward 100,000 concurrent job slots and respond to sudden demand increases.
- Start jobs in under two seconds **from compatible pre-warmed capacity**.
- Prevent cross-tenant and untrusted-to-trusted build-cache poisoning.
- Recover from job, host, Availability Zone, and Spot interruption failures.
- Provide explicit admission control, tenant fairness, budget controls, and auditable actions.

### Non-goals

- Guaranteeing that 100,000 new EC2 instances can be provisioned in under two seconds.
- Guaranteeing immediate capacity when a Region, instance family, or Spot market is constrained.
- Treating a cache digest as proof that an artifact is benign or semantically correct.
- Running arbitrary tenant code directly on a shared host kernel.

## 3. Architecture diagram

```mermaid
flowchart LR
    Dev[Developer / Git provider]
    Hook[Webhook ingress<br/>API Gateway + WAF]
    Dispatch[Run coordinator<br/>ECS service across AZs]
    Queue[SQS queues<br/>priority + per-tenant limits]
    Place[Placement and lease service<br/>DynamoDB]

    subgraph Region["AWS Region (sharded; multi-AZ)"]
      subgraph Fleet["Runner host fleet"]
        Scale[Capacity controller<br/>queue age + warm-pool targets]
        Spot[EC2 Spot ASGs<br/>diverse families and AZs]
        OD[EC2 On-Demand ASG<br/>baseline + interruption buffer]
        Host[Hardened Nitro hosts<br/>Firecracker jailer]
        Warm[Pre-booted microVM snapshots]
        Job[One Firecracker microVM per job<br/>rootless build tools + isolated scratch]
        Scale --> Spot
        Scale --> OD
        Spot --> Host
        OD --> Host
        Host --> Warm
        Warm --> Job
      end

      Cache[Cache broker<br/>tenant + trust-domain policy]
      CacheStore[S3 cache objects<br/>content-addressed + immutable]
      Registry[ECR<br/>pinned runner images]
      Egress[Controlled egress proxy<br/>VPC endpoints + allowlists]
      Telemetry[CloudWatch / OpenTelemetry<br/>metrics, audit, traces]
    end

    Dev --> Hook --> Dispatch --> Queue --> Place
    Place -->|signed short-lived job lease| Job
    Job -->|read/write only permitted namespace| Cache
    Cache --> CacheStore
    Job --> Registry
    Job --> Egress
    Job -->|logs + lifecycle events| Telemetry
    Place -->|queue depth, age, interruption events| Scale
    Job -->|completion / cancellation| Dispatch
```

## 4. Components and responsibilities

| Component | AWS / technology choice | Responsibility |
| --- | --- | --- |
| Webhook ingress | API Gateway, WAF | Verify provider signatures, reject malformed/replayed events, apply request limits, and enqueue accepted run requests. |
| Run coordinator | Stateless ECS services across AZs | Normalize events, enforce organization policy, assign stable run IDs, and coordinate job lifecycle. |
| Regional job queues | SQS standard queues partitioned by Region and priority | Buffer bursts, isolate queue classes, and provide retry and dead-letter handling. Fairness and per-tenant concurrency limits are enforced by the scheduler, not assumed from queue ordering. |
| Placement and lease service | DynamoDB | Track idempotency keys, job state, tenant quotas, runner leases, and lease expiration. Use conditional writes for ownership transitions. |
| Capacity controller | ECS service or controller on the management plane | Scale host groups and warm snapshot pools from queue age, backlog, warm-slot deficit, Spot interruption signals, and budget limits. |
| Runner host fleet | EC2 Nitro, mixed-instance Auto Scaling Groups | Provide KVM-capable hosts. Use diversified Spot for burst capacity and an On-Demand baseline; place hosts across supported AZs and instance families. |
| MicroVM runtime | Firecracker and jailer on a hardened Linux image | Create one disposable VM per job, with a guest kernel boundary and isolated scratch. Run build tools rootless inside each guest. |
| Runner image registry | ECR | Store versioned, scanned runner images and guest boot assets. Jobs use pinned digests rather than mutable tags. |
| Cache broker | Stateless service with narrowly scoped IAM | Authenticate each job lease, enforce cache namespace and trust-domain rules, verify object digests, and mediate all cache reads and writes. |
| Cache object store | S3 with versioning and encryption | Store immutable, content-addressed cache objects. Deny direct job access; broker performs conditional create and controlled reads. |
| Network egress | Private subnets, VPC endpoints, controlled proxy | Restrict access to approved package sources and required AWS services; log policy decisions. |
| Secrets and signing | Secrets Manager / KMS | Keep provider credentials and signing keys out of jobs. Broker or coordinator mints short-lived, scoped credentials. |
| Telemetry | CloudWatch, OpenTelemetry-compatible pipeline | Collect queue, placement, start latency, interruption, cache decision, security, and teardown events. |
| Infrastructure delivery | Terraform, Packer, CI validation | Provision infrastructure and build immutable, versioned host/guest images. Promote through staged environments. |

## 5. Job lifecycle and data flows

### 5.1 Job submission and placement

1. A Git provider sends an event to the API Gateway endpoint.
2. The ingress verifies the signature, timestamp/replay window, repository identity, and allowed event type. It records a deduplication key and rejects duplicates.
3. The coordinator evaluates tenant policy, then puts a normalized run request on a regional/priority SQS queue.
4. The scheduler checks tenant concurrency, budget, requested architecture, and available compatible slots. If capacity is not available, it leaves the job queued and reports queue delay rather than oversubscribing.
5. The placement service creates a conditional lease with an expiration and unique job attempt ID.
6. A warm host restores a compatible microVM snapshot, applies job-specific configuration, and reports guest readiness. The coordinator starts the job timer only after this readiness handshake.
7. The guest fetches its job payload and short-lived scoped credentials. It does not receive host IAM credentials, long-lived provider tokens, or direct instance metadata access.

```mermaid
sequenceDiagram
    participant G as Git provider
    participant I as Webhook ingress
    participant C as Coordinator
    participant Q as SQS
    participant S as Scheduler / DynamoDB
    participant H as Warm host
    participant V as Job microVM
    participant B as Cache broker

    G->>I: Signed CI event
    I->>I: Verify signature, replay window, deduplicate
    I->>C: Normalized run request
    C->>Q: Enqueue by Region and priority
    Q->>S: Eligible job
    S->>S: Check quota and create conditional lease
    S->>H: Place job with short-lived lease
    H->>V: Restore snapshot and configure isolated guest
    V-->>S: Guest-ready handshake
    V->>B: Cache request with job identity
    B->>B: Authorize trust domain and verify digest
    V-->>C: Completion, failure, or cancellation
    C->>S: Close lease and record attempt
```

### 5.2 Completion and cleanup

- The guest streams logs and lifecycle events through an authenticated channel.
- On completion, the coordinator records the exit status and final artifact references, revokes job credentials, and closes the lease.
- The host destroys the guest and its scratch storage before accepting another job. No writable filesystem, memory, process, or credentials are reused across jobs.
- A timeout, host loss, or expired lease marks the attempt as interrupted. Retry policy is based on idempotency and job type; jobs with external side effects are not blindly retried.

## 6. Isolation and security design

### 6.1 Execution boundary

- One Firecracker microVM per job; no two tenants share a guest.
- Firecracker runs under its jailer with least-privilege host configuration. Hosts expose only the required KVM, networking, and storage interfaces.
- Build tools run as an unprivileged user inside the guest. Rootless execution is defense in depth, not a replacement for the VM boundary.
- Disable guest access to EC2 instance metadata and host control sockets. Use explicit, expiring job credentials instead.
- Use unique per-job scratch and encrypted storage where applicable; securely discard ephemeral state at teardown.
- Patch host kernels and Firecracker, pin guest image digests, scan images, and roll out replacements by canary.

### 6.2 Credentials and network

- Do not inject long-lived cloud credentials, provider installation secrets, or organization-wide tokens into untrusted jobs.
- Mint short-lived credentials scoped to a single run and minimum required actions. Revoke or expire them at completion.
- Route outbound traffic through a controlled egress path with per-tenant policy, rate limits, and audit logs. Deny access to link-local metadata addresses and internal control-plane networks.
- Use VPC endpoints and private service access where possible. Do not rely on subnet placement alone as an egress security control.

### 6.3 Cache poisoning prevention

The cache broker is the sole cache access path. Cache isolation is enforced by authorization, not by a client-provided cache key alone.

| Job trust class | Cache read | Cache write | Visibility |
| --- | --- | --- | --- |
| Untrusted fork / pull request | Its own untrusted namespace and explicitly approved public inputs | Its own untrusted namespace | No access to trusted cache namespaces |
| Trusted branch build | Trusted namespace for its repository and approved toolchain | Trusted namespace only when workflow policy allows | No access to other tenants |
| Release / signing workflow | Approved trusted cache reads | Writes mediated by broker-controlled identity after policy checks | No untrusted cache access |

Required controls:

1. Derive namespace from authenticated job identity (tenant, repository, trust class); ignore attempts by the job to select a more privileged namespace.
2. Use content-addressed object keys, conditional creation, S3 versioning, and strict broker IAM. Deny jobs direct S3 permissions.
3. Verify object digests on reads and authenticate trusted cache manifests with a broker-controlled signing key that jobs cannot access.
4. Never promote untrusted cache entries to a trusted namespace. A trusted cache miss causes a rebuild from source.
5. Keep cache metadata and authorization decisions auditable. Apply retention and size quotas per tenant.

Content addressing and signatures protect integrity and provenance; they do not prove that cached build outputs are safe. Trusted workflows must still apply their normal dependency, artifact, and release validation.

## 7. Scaling, capacity, and cost controls

### 7.1 Capacity model

Capacity must be calculated from the selected runner profile and measured host packing efficiency:

```text
required_guest_vCPU = concurrent_jobs × vCPU_per_job
required_guest_memory = concurrent_jobs × memory_per_job
required_hosts = ceil(concurrent_jobs / measured_jobs_per_host)
warm_slots = baseline_slots + slots needed during the measured scale-out delay
```

For illustration only, 100,000 simultaneous jobs at 2 vCPU and 4 GiB each require **200,000 guest vCPU and 400,000 GiB of guest memory**, before host overhead, system reserves, uneven packing, or headroom. This is a large regional fleet and requires explicit AWS quota, subnet/IP, network, storage, and budget planning. Validate actual host density with representative jobs; do not assume theoretical packing.

### 7.2 Burst strategy

- Partition scheduling and capacity into independent regional cells to limit blast radius.
- Maintain a configurable warm pool sized to the agreed burst envelope and measured EC2 scale-out delay.
- Keep a stable On-Demand floor; use diversified Spot instance pools for interruptible burst capacity.
- Scale from queue age and compatible warm-slot deficit, with cooldowns and maximum spend/concurrency limits.
- Use Spot interruption notices to stop new placements, preserve logs, and terminate or retry safe jobs.
- Apply per-tenant concurrency and spend quotas. When the fleet is full, queue work or reject it under an explicit policy; never treat unbounded queue growth as successful scaling.
- Consider Savings Plans/Reserved capacity for predictable baseline demand and Spot for flexible, restartable work.

### 7.3 Startup SLO

The under-2-second target is measured from scheduler placement on a compatible pre-warmed host to the guest-ready handshake. The pool must already have capacity for the requested image, architecture, and resource profile.

Track p50/p95/p99 startup latency and warm-pool hit rate. If the pool misses, the job is queued for capacity; starting new EC2 instances is a slower path with no two-second guarantee. The SLO should state its percentile, measurement window, supported image classes, and behavior during capacity exhaustion before production launch.

## 8. Reliability and failure handling

| Failure | Expected behavior |
| --- | --- |
| Duplicate webhook | Deduplicate by provider event/run identity; no duplicate active attempt. |
| Coordinator restart | Re-read durable queue and lease state; resume or expire work based on lease. |
| Worker/host crash | Expire the lease, mark the attempt interrupted, and retry only if safe and within retry policy. |
| Spot interruption | Stop assigning work to the host, emit lifecycle event, preserve logs, and retry eligible jobs elsewhere. |
| Cache broker/store unavailable | Fail cache operations explicitly or continue without cache per job policy; never bypass authorization or silently accept unverified content. |
| Regional/AZ capacity loss | Route new work to healthy cells when policy allows; queue work if capacity is unavailable. Jobs are not assumed to migrate live between hosts. |
| Poisoned or invalid image | Stop image promotion, roll back to the last approved digest, and quarantine affected capacity. |

Use idempotent job attempts, conditional lease transitions, bounded retries with jitter, dead-letter queues, and explicit terminal states. Alert on queue age and lease expiry, not just service health checks.

## 9. Observability and operational objectives

Measure and retain:

- Queue depth and oldest-job age by Region, tenant, priority, and trust class.
- Warm-slot count, warm-pool hit/miss, EC2 launch latency, host packing, and capacity-controller actions.
- Accepted-to-guest-ready latency percentiles and job completion/interruption/retry rates.
- Spot interruption rate and On-Demand/Spot mix, cost per successful job, and spend against budget.
- Cache hit rate, namespace authorization denials, digest failures, and bytes read/written per tenant.
- Guest teardown verification, image digest, lease lifecycle, and security-relevant network decisions.

Page on sustained startup SLO misses, exhausted warm pools, growing queue age, failed teardown, unexpected cache trust-domain denial patterns, digest mismatch, or AWS quota errors. Keep audit logs separate from untrusted job logs and restrict access to both.

## 10. Deployment and rollout

1. Build pinned host and guest images with Packer; scan and test Firecracker configuration.
2. Provision network, IAM, queues, tables, storage, and capacity groups with Terraform. Validate policy and drift in CI.
3. Deploy a small canary cell and run adversarial isolation, cache-boundary, interruption, and cleanup tests.
4. Load-test with realistic job mixes and controlled burst profiles; validate quota, IP, bandwidth, and warm-slot assumptions.
5. Increase regional capacity gradually. Promote image digests only after health and security checks pass.
6. Practice Spot interruption, AZ loss, cache outage, and capacity-exhaustion runbooks before production onboarding.

## 11. Key design decisions and trade-offs

- **Firecracker microVMs over shared-kernel containers:** Stronger tenant isolation at the cost of host runtime complexity and snapshot management.
- **Warm pool for the latency objective:** Enables a fast start path but incurs idle capacity cost; pool size is an explicit latency-versus-cost control.
- **Spot plus On-Demand:** Reduces variable compute cost while acknowledging interruption and availability limits. Spot is not the reliability floor.
- **S3 behind a cache broker:** Centralizes authorization and audit; adds a service dependency and request path that must be scaled and made highly available.
- **Regional cells and queues:** Bound failure domains and enable independent scaling, at the cost of more operational components and routing logic.

## 12. Assumptions and open decisions

Resolve these before implementation:

- Which Git providers, event types, Regions, and data residency constraints are required?
- What are the runner CPU, memory, architecture, disk, duration, and privileged-build requirements?
- What fraction of workloads is untrusted, and which tenant boundaries are required (repository, organization, or customer)?
- What percentile and measurement window define the two-second startup objective?
- What burst ramp duration and minimum warm capacity are acceptable for the 50x traffic scenario?
- What retry semantics are acceptable for jobs with external side effects?
- What are the target availability, queue-delay, retention, and per-job cost objectives?
- Which package registries and external endpoints must be allowlisted?

Until these are answered and validated with AWS quotas and load tests, 100,000 concurrent runners and a 50x burst are design targets, not a capacity or availability guarantee.
