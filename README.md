# Yauhen Mikhalchuk

Platform engineer who builds the agent harnesses that let Claude run production infrastructure safely.
Based near Warsaw, working remotely with EU teams.

## What I build

- **Agent harnesses for infrastructure work.** Orchestrated Claude Code sessions with skills, reviewer agents and hooks. Every change lands as a pull request that a human approves.
- **MCP servers.** Small, dependency-light servers with narrow, read-mostly tool sets, configured per project.
- **Guardrails.** Hooks that block leaked secrets and manual infrastructure changes; an LLM judge that can veto a change but never approve one.
- **The platforms underneath.** Multi-cloud Kubernetes, Terraform and OpenTofu, GitOps, keyless CI, cost baselines.

## Selected work

- GCP-to-GCP platform migration for a fintech: 17 production services across three environments, cut over in one window.
- Multi-tenant data platform on three cloud providers: 340+ infrastructure pull requests merged in seven weeks through guardrailed agents, each one reviewed and approved by me.
- Cost optimization plan worth 42–56% of a company's GCP bill, built item by item from billing data.

## Tooling I maintain (private, in active use)

- **OpsKit**: a Claude Code toolkit for platform and SRE work: reviewer agents, playbooks, guardrail hooks.
- **MigrationKit**: agents plus a deterministic engine that plan a cloud migration from discovery to cutover.
- **GWorkKit**: a per-project Google Workspace MCP server that reads mail, calendar and docs and never sends or deletes.
- **cost-app**: a multi-provider infrastructure cost tool with a CLI, an HTML report and a read-only MCP server.

## Current focus

- Deciding when an agent's infrastructure change is safe to merge: evals, judges, evidence.
- Context and token economy in long agent sessions.
- Turning tooling from real engagements into project-neutral kits.

## Stack

Claude Code · MCP · Python · Terraform / OpenTofu · Terragrunt · Kubernetes · Argo CD · GitHub Actions · GCP · Hetzner · DigitalOcean · Cloudflare · PostgreSQL · BigQuery · Prometheus / Grafana

## Contact

[LinkedIn](https://www.linkedin.com/in/yauhen-mikhalchuk). Open to Senior AI Platform and platform engineering roles, remote, EU.
