# Hi, I'm Jitan Gupta

**Platform engineer for cloud, Kubernetes and AI.** Based in Mumbai, India, working remotely with teams worldwide.

I move SaaS platforms to Kubernetes without downtime, set up observability that people trust, and build AI on top of the platform. Eleven years of production software: mostly .NET full stack, then Kubernetes, Azure and platform engineering.

[Website](https://jitangupta.com) · [Services](https://jitangupta.com/services/) · [Case studies](https://jitangupta.com/case-studies/) · [YouTube](https://www.youtube.com/@jitangupta) · [LinkedIn](https://www.linkedin.com/in/jitangupta/) · hi@jitangupta.com

<!-- Optional, if you are still looking: -->
<!-- **Open to full-time remote platform engineering roles.** -->

## What I work on

- **Kubernetes migration.** VMs to AKS, EKS or OKE, with the rollback path planned before the cutover.
- **Observability.** Grafana, Loki and Mimir, with alerts tuned until each one means someone should act.
- **AI on your platform.** RAG pipelines, MCP servers and agents running on your own cloud.

## Production work

| Case study | What happened |
|---|---|
| [Zero-downtime migration to AKS for 400+ tenants](https://jitangupta.com/case-studies/multi-tenant-aks-migration/) | 14 microservices moved from Azure VMs to AKS. Zero downtime per tenant. Tenant onboarding cut from weeks to 30 minutes. |
| [Regional observability hubs on AKS](https://jitangupta.com/case-studies/regional-observability-hubs-aks/) | One hub per region under data residency rules, with Prometheus agent mode, Fluent Bit, Mimir, Loki and Grafana. Weekly production alerts down more than 90%. |
| [First weeks of Kubernetes in production](https://jitangupta.com/case-studies/first-weeks-kubernetes-production-aks/) | What broke under AKS node patching and what fixed it: init containers, Pod Disruption Budgets, topology spread. Alerts went from about 270 in week one to 6-25 a week. |
| [Custom ASP.NET Identity migration](https://jitangupta.com/case-studies/user-management-migration/) | Off the deprecated Membership framework. 50K+ daily authentications, no forced password resets, no data lost. |
| [AI release orchestration (homelab POC)](https://jitangupta.com/case-studies/probabilistic-deployment-orchestration/) | RAG pipeline with Azure OpenAI and Qdrant that decides which tenants need a release. Built on modeled data, not in production. |

## Open source

- [PromptMate](https://jitangupta.com/promptmate/): Chrome extension with a prompt library sidebar for ChatGPT, Claude, DeepSeek and Kimi.
- [Agent QA Harness](https://github.com/jitangupta/agent-qa-harness): template for using AI agents as browser QA operators.
- [cb-mcp-server](https://github.com/jitangupta/cb-mcp-server): MCP server connecting Content Board to Claude.
- [File Safety Guard](https://github.com/jitangupta/file-safety-guard): Claude Code plugin that blocks accidental file deletes and overwrites.
- [Content Board](https://github.com/jitangupta/content-board): YouTube content management PWA (React, Firebase).
- [jitangupta.com](https://github.com/jitangupta/jitangupta-site): my site, built with Astro and Tailwind CSS.

## Stack

Kubernetes (AKS) · Helm · ArgoCD · Istio · Terraform · Prometheus · Grafana · Loki · Mimir · Fluent Bit · Azure · .NET · TypeScript · Python · MCP

## Writing and video

- [Production-Safe AI Code: a 5-Check framework before you ship](https://jitangupta.com/writing/production-safe-ai-code/)
- [Evals and golden sets: notes from building my first eval harness](https://jitangupta.com/writing/evals-and-golden-sets/)
- [The IDE is escaping the codebase](https://jitangupta.com/writing/the-ide-is-escaping-the-codebase/)
- [YouTube](https://www.youtube.com/@jitangupta): tutorials in Hinglish on AI tools, Kubernetes and cloud engineering.

---

Moving a platform to Kubernetes, or fixing noisy alerts? [Tell me about it](https://jitangupta.com/contact/).
