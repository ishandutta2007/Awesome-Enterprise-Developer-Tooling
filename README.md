<div align="center">

![Awesome Enterprise Developer Tooling](assets/banner.svg)

<p>
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Enterprise-Developer-Tooling/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Enterprise-Developer-Tooling?style=flat-square&color=gold" alt="Stars"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-Enterprise-Developer-Tooling/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome"/></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

</div>

# 🚀 Awesome Enterprise Developer Tooling

**Curated Directory of Enterprise Developer Tools, SaaS Platforms, AI-Native IDEs, DevSecOps, Infrastructure-as-Code (IaC), Container Runtimes & Open-Source Projects**

*Last updated: December 2026*

This repository tracks the leading **SaaS/commercial platforms** and **open-source GitHub projects** powering modern **Enterprise Developer Tooling** and **Platform Engineering**. From Git forges, CI/CD pipelines, and AI coding agents to API testing, declarative Infrastructure-as-Code, containerization, internal developer portals (IDPs), and agile issue tracking—these tools streamline the end-to-end software delivery lifecycle (SDLC).

> 💡 **Contributions welcome!** Open a PR to add or update entries. Keep descriptions factual and link to official sites.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🔓 Open-Source GitHub Projects](#-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⭐ Star History](#-star-history)

---

## 📊 Sector Overview & Market Dynamics

The global **Enterprise Developer Tools** market is valued at approximately **$7.4B–$7.6B in 2026** (up from ~$6.4B in 2025, growing at a ~14%–16% CAGR), with AI-native code assistants and agentic engineering platforms expanding even faster at >45% CAGR. The sector exhibits a **hybrid market structure**: **moderately concentrated at the top** around mega-platforms (such as Microsoft/GitHub, Palantir, and Databricks), while **heavily fragmented across specialized niches** (AI IDEs, API clients, IaC, and DevSecOps) due to bottom-up developer adoption and best-of-breed toolchains.

---

## ☁️ SaaS / Hosted Platforms

*Sorted by Company Size (Valuation / Revenue, descending).*

| Product | Description | Company Size (Valuation / Revenue) | Starting Price | Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- | :--- |
| **[GitHub (Enterprise & GitHub Copilot)](https://github.com)** | World's leading cloud source-code hosting, pull-request collaboration, GitHub Actions CI/CD, Advanced Security scanning, and AI-assisted software development platform. | **~$3.3T–$3.45T** market cap (Microsoft); GitHub >**$1B** ARR | **Platform:** $4/user/mo (Team), $21/user/mo (Enterprise). **Copilot:** $10/mo (Pro), $19/user/mo (Business) | **Platform Free (Forever):** Unlimited public/private repos, 2,000 CI/CD Action mins/mo, 500 MB Packages storage. **Copilot Free:** ~2,000 code completions & 50 chat requests/mo. |
| **[Palantir Developer Tools (Ontology SDK, Code Workspaces & DevOps)](https://palantir.com)** | Enterprise developer suite providing type-safe Python/TypeScript Ontology SDKs (OSDK), containerized VS Code/Jupyter workspaces, automated CI/CD checks, and Marketplace packaging. | **~$501B** market cap; **~$8.53B** FY26E revenue ($4.48B FY25) | ~$10,000–$50,000+/mo (enterprise commitments; AWS Marketplace benchmarks ~$50,000/unit/mo) | **Developer Tier (Free forever):** Up to 5 users, 1 Organization workspace, ~50–60 Ontology object types, GA apps only, and strict LLM TPM/RPM rate limits. |
| **[Databricks Developer Tools (Asset Bundles, CLI & VS Code Extension)](https://databricks.com)** | Software engineering toolkit for lakehouse projects enabling Infrastructure-as-Code bundle deployments, local IDE execution via Databricks Connect, and automated CI/CD testing. | **$236B** valuation; **>$8B** annual revenue run-rate | $0.07/DBU (AI/ML), $0.15/DBU (Jobs Classic), $0.22/DBU (SQL Classic), $0.40/DBU (All-Purpose) | **Free Edition (Free forever, non-commercial):** Serverless compute only, 1 `2X-Small` SQL warehouse, 5 concurrent job tasks, 1 active Lakeflow pipeline, 3 apps (24h auto-shutdown), daily fair-usage quota. **Free Trial:** 14 days (up to $400 credits). |
| **[Cursor](https://cursor.com)** | AI-native code editor built on VS Code featuring whole-codebase indexing, multi-file Composer edits, predictive Tab autocomplete, and autonomous background coding agents. | **$60B** acquisition by SpaceX (2026); **>$4B** ARR | $8/mo (Plus) / $20/mo (Legacy Pro) / $30/mo (Premium) | **Hobby (Free forever):** Limited native-model (Grok/Composer) Agent & Chat quota, ~2,000 code completions/mo, no third-party frontier models (Claude/GPT) or BYOK. |
| **[GitLab (Dedicated & Ultimate)](https://gitlab.com)** | Comprehensive DevSecOps platform uniting Git repositories, built-in CI/CD pipelines, container registries, vulnerability scanning, and agile planning in a single application. | **~$8.1B–$8.8B** market cap; **$955.2M** FY26 revenue (>$1B ARR) | $29/user/mo (Premium, billed annually) | **Free Tier (Forever):** Max 5 users per top-level group (SaaS), 400 CI/CD compute mins/mo, 10 GiB storage per project, basic SAST & container scanning. |
| **[HashiCorp Terraform & HCP Terraform](https://terraform.io)** | Industry-standard Infrastructure-as-Code platform managing cloud, edge, and SaaS resources declaratively with state locking, policy-as-code (Sentinel), and private module registries. | **$6.4B** acquisition by IBM (2025); **~$583M–$646M** annual revenue | ~$0.10/resource/mo (Essentials); ~$0.47/resource/mo (Standard) | **Free Tier (Forever):** Up to 500 managed resources, unlimited users, 1 concurrent run, remote state, VCS integration, SSO, and Sentinel/OPA policy-as-code. |
| **[Postman](https://postman.com)** | Collaborative API platform for designing, mocking, testing, documenting, and monitoring REST, GraphQL, gRPC, and WebSocket APIs across enterprise engineering teams. | **$5.6B** peak valuation (~$2.1B–$3.0B secondary); **~$270M–$313M** est. ARR | $9/mo (Solo, billed annually); $19/user/mo (Team, billed annually) | **Free Tier (Forever):** 1 user only, 100 AI credits/mo, 1,000 API monitoring requests/mo, 5 integrations, unlimited collection runs & mock servers. |
| **[Linear](https://linear.app)** | High-velocity issue tracking, sprint planning, and product roadmap platform engineered for software teams with keyboard-first workflows and tight GitHub/GitLab/Sentry integrations. | **$2.5B** valuation (2026); **>$100M** ARR | $10/user/mo (Basic, billed annually); $16/user/mo (Business, billed annually) | **Free Tier (Forever):** Unlimited members, max 2 teams, hard cap of 250 non-archived issues, 10 MB file upload limit. |
| **[Docker (Docker Desktop, Docker Hub & Docker Scout)](https://docker.com)** | Ubiquitous container development workflow suite providing local container runtimes, multi-arch image builds (`Buildx`), trusted registries, and software supply-chain security insights. | **$2.1B** peak valuation; **~$190M–$210M+** est. ARR | $9/mo (Pro, billed annually); $15/user/mo (Team, billed annually) | **Personal (Free forever):** 1 user, <250 employees & <$10M revenue for commercial Desktop use, 100 Hub pulls/hr, 1 private repo, 1 Docker Scout repo. |
| **[Pulumi Cloud](https://pulumi.com)** | Modern Infrastructure-as-Code platform empowering engineers to define, deploy, and govern cloud infrastructure using general-purpose languages (TypeScript, Python, Go, C#, Java, YAML). | **~$187M–$392M** est. valuation; **~$17M–$27M** est. ARR | $40/mo (Essentials, includes unlimited users & 500 managed resources) | **Free Tier (Forever):** 1 user only, 500 workflow/deployment mins/mo, 1 delivery pipeline, unlimited projects/stacks/update history (no webhooks, OIDC, or Neo AI). |

---

## 🔓 Open-Source GitHub Projects

*Sorted by GitHub_Stars (descending).*

- **[OpenHands (`All-Hands-AI/OpenHands`)](https://github.com/All-Hands-AI/OpenHands)** [![GitHub Repo stars](https://img.shields.io/github/stars/All-Hands-AI/OpenHands?style=social&color=white)](https://github.com/All-Hands-AI/OpenHands/stargazers)  
  Open-source autonomous AI software engineering agent platform capable of modifying code, running commands, browsing, and resolving complex GitHub issues.

- **[Hoppscotch (`hoppscotch/hoppscotch`)](https://github.com/hoppscotch/hoppscotch)** [![GitHub Repo stars](https://img.shields.io/github/stars/hoppscotch/hoppscotch?style=social&color=white)](https://github.com/hoppscotch/hoppscotch/stargazers)  
  Sleek, self-hostable open-source API development ecosystem supporting REST, GraphQL, WebSocket, SSE, MQTT, and team workspaces via web or lightweight desktop apps.

- **[Cline (`cline/cline`)](https://github.com/cline/cline)** [![GitHub Repo stars](https://img.shields.io/github/stars/cline/cline?style=social&color=white)](https://github.com/cline/cline/stargazers)  
  Autonomous AI coding agent for VS Code capable of planning multi-file edits, running terminal commands, and fixing test failures with human-in-the-loop approval.

- **[Plane (`makeplane/plane`)](https://github.com/makeplane/plane)** [![GitHub Repo stars](https://img.shields.io/github/stars/makeplane/plane?style=social&color=white)](https://github.com/makeplane/plane/stargazers)  
  Open-source, self-hostable project management and issue tracking platform (Jira/Linear alternative) with cycles, modules, and analytics.

- **[Gitea (`go-gitea/gitea`)](https://github.com/go-gitea/gitea)** [![GitHub Repo stars](https://img.shields.io/github/stars/go-gitea/gitea?style=social&color=white)](https://github.com/go-gitea/gitea/stargazers)  
  Lightweight, self-hosted open-source Git forge written in Go offering pull requests, code review, built-in GitHub-Actions-compatible CI/CD runners, and package registries.

- **[Bruno (`usebruno/bruno`)](https://github.com/usebruno/bruno)** [![GitHub Repo stars](https://img.shields.io/github/stars/usebruno/bruno?style=social&color=white)](https://github.com/usebruno/bruno/stargazers)  
  Fast, offline-first, Git-friendly open-source API client storing collections directly as plain-text `.bru` files inside your repository—eliminating cloud sync lock-in.

- **[Trivy (`aquasecurity/trivy`)](https://github.com/aquasecurity/trivy)** [![GitHub Repo stars](https://img.shields.io/github/stars/aquasecurity/trivy?style=social&color=white)](https://github.com/aquasecurity/trivy/stargazers)  
  Comprehensive open-source vulnerability, misconfiguration, secret, and SBOM scanner for containers, Kubernetes, IaC, and Git repositories.

- **[Continue (`continuedev/continue`)](https://github.com/continuedev/continue)** [![GitHub Repo stars](https://img.shields.io/github/stars/continuedev/continue?style=social&color=white)](https://github.com/continuedev/continue/stargazers)  
  Leading open-source AI code assistant extension for VS Code and JetBrains enabling custom autocomplete, codebase chat, and agent edits using any local (Ollama/vLLM) or cloud LLM.

- **[Backstage (`backstage/backstage`)](https://github.com/backstage/backstage)** [![GitHub Repo stars](https://img.shields.io/github/stars/backstage/backstage?style=social&color=white)](https://github.com/backstage/backstage/stargazers)  
  CNCF graduated open-source Internal Developer Portal (IDP) framework created by Spotify for unifying service catalogs, software templates, and TechDocs.

- **[VSCodium (`VSCodium/vscodium`)](https://github.com/VSCodium/vscodium)** [![GitHub Repo stars](https://img.shields.io/github/stars/VSCodium/vscodium?style=social&color=white)](https://github.com/VSCodium/vscodium/stargazers)  
  Community-driven, freely-licensed binary distribution of Microsoft's VS Code editor without telemetry or proprietary branding.

- **[Infisical (`Infisical/infisical`)](https://github.com/Infisical/infisical)** [![GitHub Repo stars](https://img.shields.io/github/stars/Infisical/infisical?style=social&color=white)](https://github.com/Infisical/infisical/stargazers)  
  Modern open-source secrets management and developer `.env` synchronization platform delivering secrets securely across local machines, CI/CD pipelines, and Kubernetes.

- **[Podman (`containers/podman`)](https://github.com/containers/podman)** [![GitHub Repo stars](https://img.shields.io/github/stars/containers/podman?style=social&color=white)](https://github.com/containers/podman/stargazers)  
  Daemonless, rootless OCI container engine for developing, managing, and running containers and Kubernetes-compatible pods on Linux, macOS, and Windows.

- **[OpenTofu (`opentofu/opentofu`)](https://github.com/opentofu/opentofu)** [![GitHub Repo stars](https://img.shields.io/github/stars/opentofu/opentofu?style=social&color=white)](https://github.com/opentofu/opentofu/stargazers)  
  Linux Foundation open-source Infrastructure-as-Code engine forked from Terraform supporting the full provider ecosystem, client-side state encryption, and community-driven enhancements.

- **[Harbor (`goharbor/harbor`)](https://github.com/goharbor/harbor)** [![GitHub Repo stars](https://img.shields.io/github/stars/goharbor/harbor?style=social&color=white)](https://github.com/goharbor/harbor/stargazers)  
  CNCF graduated open-source cloud-native artifact registry storing, signing (`Cosign`), and vulnerability-scanning (`Trivy`) OCI container images and Helm charts.

- **[Pulumi (`pulumi/pulumi`)](https://github.com/pulumi/pulumi)** [![GitHub Repo stars](https://img.shields.io/github/stars/pulumi/pulumi?style=social&color=white)](https://github.com/pulumi/pulumi/stargazers)  
  Apache 2.0-licensed open-source Infrastructure-as-Code CLI and SDK engine supporting self-hosted S3/GCS/Azure/local state backends with TypeScript, Python, Go, Rust, and C#.

- **[Argo CD (`argoproj/argo-cd`)](https://github.com/argoproj/argo-cd)** [![GitHub Repo stars](https://img.shields.io/github/stars/argoproj/argo-cd?style=social&color=white)](https://github.com/argoproj/argo-cd/stargazers)  
  Declarative, GitOps continuous delivery tool for Kubernetes automating application deployment and lifecycle synchronization from Git repositories.

- **[GitLab Community Edition (`gitlabhq/gitlabhq`)](https://github.com/gitlabhq/gitlabhq)** [![GitHub Repo stars](https://img.shields.io/github/stars/gitlabhq/gitlabhq?style=social&color=white)](https://github.com/gitlabhq/gitlabhq/stargazers)  
  Comprehensive open-source DevSecOps platform providing self-hosted Git repositories, GitLab CI/CD runners, issue boards, wiki documentation, and container registries.

- **[Coder (`coder/coder`)](https://github.com/coder/coder)** [![GitHub Repo stars](https://img.shields.io/github/stars/coder/coder?style=social&color=white)](https://github.com/coder/coder/stargazers)  
  Open-source Cloud Development Environment (CDE) platform provisioning reproducible, Terraform-defined remote workspaces across Kubernetes, VMs, and cloud providers.

- **[SonarQube Community (`SonarSource/sonarqube`)](https://github.com/SonarSource/sonarqube)** [![GitHub Repo stars](https://img.shields.io/github/stars/SonarSource/sonarqube?style=social&color=white)](https://github.com/SonarSource/sonarqube/stargazers)  
  Industry-standard open-source static application security testing (SAST) and code quality analyzer catching bugs, security flaws, and anti-patterns in pull requests.

- **[Woodpecker CI (`woodpecker-ci/woodpecker`)](https://github.com/woodpecker-ci/woodpecker)** [![GitHub Repo stars](https://img.shields.io/github/stars/woodpecker-ci/woodpecker?style=social&color=white)](https://github.com/woodpecker-ci/woodpecker/stargazers)  
  Lightweight, container-native open-source CI/CD engine (forked from Drone CI) with pipeline-as-code workflows and multi-forge support.

---

## 🤝 How to Contribute

1. Fork this repository.
2. Add or update an entry in the appropriate section (maintaining the sort order).
3. Ensure descriptions are factual, concise, and link to official sites or repositories.
4. Open a Pull Request!

---

## 💖 Support

Thank you for exploring **Awesome Enterprise Developer Tooling**! 🙏

If you found this curated list helpful:
- ⭐ **Star** this repository to show your support and help others discover it.
- 🍴 **Fork** it to customize or contribute new tools.
- 📢 **Share** it with your team, colleagues, and developer community.
- ☕ **Buy me a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007) to support ongoing maintenance and updates.

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Enterprise-Developer-Tooling&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Enterprise-Developer-Tooling&type=date&legend=top-left)
