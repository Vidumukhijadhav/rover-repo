User: 100k Ephemeral CI/CD Runners on a Tight Budget: Architect an auto-scaling build infrastructure that provisions isolated, rootless microVMs or containers from cold start in under 2 seconds, handles sudden 50x traffic spikes using preemptible/spot instances, and guarantees zero build-cache poisoning across untrusted multi-tenant jobs.

Think as a senior devops engineer and you have to do this task and use aws cloud and other t ools to achieve this task create archietecture diagram

Copilot: I’ll inspect the project structure and existing documentation, then add a focused architecture diagram suited to this repository.

Ran terminal command: find . -maxdepth 2 -type f -not -path './.git/*' -print | sort | head -200

Ran terminal command: git status --short && git rev-parse --show-toplevel

Ran terminal command: find . -maxdepth 3 -type f \( -iname 'readme*' -o -iname '*.md' -o -iname '*.tf' \) -not -path './.git/*' -print | sort | head -100

Ran terminal command: pwd; ls -la; git check-ignore -v rover-task rover-task/* || true

The workspace is empty, so I’ll add one self-contained design document. It will distinguish sub-2-second launches from prewarmed capacity versus true EC2 cold starts and make the cache trust boundary explicit.

Edit 

Ran terminal command: grep -nE '```mermaid|100k|sub-2-second|cache poisoning|Spot|On-Demand' architecture.md; git status --short -- architecture.md

Ran terminal command: git diff --check --no-index /dev/null architecture.md; test $? -eq 1

Added artifact "Ephemeral CI/CD runner architecture"
Completed with input: {
  "items": [
    {
      "type": "file",
      "label": "Ephemeral CI/CD runner architecture",
      "isArtifact": true,
      "uri": "file:///home/vidumukhi/Desktop/rover-task/architecture.md"
    }
  ]
}

Created the architecture diagram and design in `architecture.md`.

It covers AWS dispatch and queueing, Firecracker microVMs, Spot/On-Demand scaling, cache trust boundaries, and operational constraints. The sub-2-second target depends on warm hosts and pre-booted snapshots; it cannot be guaranteed for fresh EC2 launches or unavailable Spot capacity.

Whitespace checks passed.

User: i want  A system architecture and design document

Copilot: Read 
Completed with input: {
  "path": "/home/vidumukhi/Desktop/rover-task/architecture.md"
}

I’ll expand the current diagram into a system architecture and design document, including runtime workflows, security and cache controls, scaling assumptions, failure handling, and operational SLOs.

Edit 

Edit 

Ran terminal command: git diff --check --no-index /dev/null architecture.md; test $? -eq 1

Ran terminal command: wc -l -w architecture.md; git status --short -- architecture.md

Ran terminal command: grep -nE '^## |^### |^```mermaid|^```$|100,000|cache poisoning|under 2 seconds' architecture.md

Edit 

Ran terminal command: grep -c '^```mermaid$' architecture.md; grep -c '^```$' architecture.md; git status --short -- architecture.md

Ran terminal command: git diff --no-index --check /dev/null architecture.md; rc=$?; if [ "$rc" -gt 1 ]; then exit "$rc"; fi

Expanded `architecture.md` into a system architecture and design document. It now includes architecture and sequence diagrams, component responsibilities, job lifecycle, isolation and cache-security controls, scaling and capacity assumptions, failure handling, observability, rollout guidance, and open decisions.

Whitespace validation passed. The document clarifies that the under-2-second startup target applies to available warm capacity—not newly provisioned EC2 instances.

