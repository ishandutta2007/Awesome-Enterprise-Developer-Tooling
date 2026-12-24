# Awesome-Enterprise-Developer-Tooling

# Top Enterprise Developer Tooling Ecosystem

**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  
*Focused on Git Forges & CI/CD Pipelines, AI-Native IDEs & Coding Agents, API Testing & Mocking Clients, Infrastructure-as-Code (IaC), Container Runtimes, Internal Developer Portals & Issue Trackers*  
**Last updated: December 2026**

This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Enterprise Developer Tooling**. These developer platforms, CLIs, IDEs, and automation engines streamline the entire software delivery lifecycle—spanning source control and automated CI/CD, AI-assisted code editing, API design and testing, declarative Infrastructure-as-Code, containerization, internal developer portals, and agile issue tracking.

**Examples** include Palantir Developer Tools (Foundry SDKs, OSDK & Code Workspaces), Databricks Developer Tools (Asset Bundles, VS Code Extension & SDKs), GitHub, GitLab, Cursor, Postman, Terraform (HCP Terraform), Pulumi, Docker (Docker Desktop & Hub), and Linear (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, Git forges & CI/CD engines (Forgejo, Gitea, GitLab CE, Woodpecker CI, Argo CD), AI coding editors & CLI agents (Continue, Cline, Aider, OpenHands, VSCodium), API clients (Bruno, Hoppscotch, Insomnia/Yaak), IaC & container engines (OpenTofu, Pulumi OSS, Podman, Nerdctl), and issue trackers/developer portals (Plane, Huly, Backstage) — ideal for platform engineers, DevOps/SRE teams, software architects, and enterprise developers.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Palantir Developer Tools (Ontology SDK, Code Workspaces & DevOps)](https://palantir.com)**  
  Enterprise developer suite providing type-safe Python/TypeScript Ontology SDKs (OSDK), containerized VS Code/Jupyter workspaces, automated CI/CD checks, and Marketplace packaging.

- **[Databricks Developer Tools (Asset Bundles, CLI & VS Code Extension)](https://databricks.com)**  
  Software engineering toolkit for lakehouse projects enabling Infrastructure-as-Code bundle deployments, local IDE execution via Databricks Connect, and automated CI/CD testing.

- **[GitHub (Enterprise & GitHub Copilot)](https://github.com)**  
  World's leading cloud source-code hosting, pull-request collaboration, GitHub Actions CI/CD, Advanced Security scanning, and AI-assisted software development platform.

- **[GitLab (Dedicated & Ultimate)](https://gitlab.com)**  
  Comprehensive DevSecOps platform uniting Git repositories, built-in CI/CD pipelines, container registries, vulnerability scanning, and agile planning in a single application.

- **[Cursor](https://cursor.com)**  
  AI-native code editor built on VS Code featuring whole-codebase indexing, multi-file Composer edits, predictive Tab autocomplete, and autonomous background coding agents.

- **[Postman](https://postman.com)**  
  Collaborative API platform for designing, mocking, testing, documenting, and monitoring REST, GraphQL, gRPC, and WebSocket APIs across enterprise engineering teams.

- **[HashiCorp Terraform & HCP Terraform](https://terraform.io)**  
  Industry-standard Infrastructure-as-Code platform managing cloud, edge, and SaaS resources declaratively with state locking, policy-as-code (Sentinel), and private module registries.

- **[Pulumi Cloud](https://pulumi.com)**  
  Modern Infrastructure-as-Code platform empowering engineers to define, deploy, and govern cloud infrastructure using general-purpose languages (TypeScript, Python, Go, C#, Java, YAML).

- **[Docker (Docker Desktop, Docker Hub & Docker Scout)](https://docker.com)**  
  Ubiquitous container development workflow suite providing local container runtimes, multi-arch image builds (`Buildx`), trusted registries, and software supply-chain security insights.

- **[Linear](https://linear.app)**  
  High-velocity issue tracking, sprint planning, and product roadmap platform engineered for software teams with keyboard-first workflows and tight GitHub/GitLab/Sentry integrations.

## Open-Source GitHub Projects

- **[Forgejo (`forgejo/forgejo`) & Gitea (`go-gitea/gitea`)](https://codeberg.org)**  
  Flagship lightweight, self-hosted open-source Git forges written in Go offering pull requests, code review, built-in GitHub-Actions-compatible CI/CD runners, container/package registries, and low resource usage.

- **[GitLab Community Edition (`gitlabhq/gitlabhq`)](https://gitlab.com)**  
  Comprehensive open-source DevSecOps platform providing self-hosted Git repositories, GitLab CI/CD runners, issue boards, wiki documentation, and container registries.

- **[OpenTofu (`opentofu/opentofu`)](https://github.com)**  
  Linux Foundation open-source Infrastructure-as-Code engine forked from Terraform supporting the full provider ecosystem, client-side state encryption, and community-driven enhancements.

- **[Pulumi (`pulumi/pulumi`)](https://github.com)**  
  Apache 2.0-licensed open-source Infrastructure-as-Code CLI and SDK engine supporting self-hosted S3/GCS/Azure/local state backends with TypeScript, Python, Go, Rust, and C#.

- **[Bruno (`usebruno/bruno`)](https://github.com)**  
  Fast, offline-first, Git-friendly open-source API client storing collections directly as plain-text `.bru` files inside your repository—eliminating cloud sync lock-in.

- **[Hoppscotch (`hoppscotch/hoppscotch`)](https://github.com)**  
  Sleek, self-hostable open-source API development ecosystem supporting REST, GraphQL, WebSocket, SSE, MQTT, and team workspaces via web or lightweight desktop apps.

- **[Continue (`continuedev/continue`)](https://github.com)**  
  Leading open-source AI code assistant extension for VS Code and JetBrains enabling custom autocomplete, codebase chat, and agent edits using any local (Ollama/vLLM) or cloud LLM.

- **[Cline (`cline/cline`) & Aider (`Aider-AI/aider`)](https://github.com)**  
  Powerful open-source autonomous AI coding agents for VS Code and terminals capable of planning multi-file edits, running terminal commands, and fixing test failures with human approval.

- **[OpenHands (`All-Hands-AI/OpenHands`)](https://github.com)**  
  Open-source autonomous AI software engineering agent platform capable of writing code, executing commands in sandboxed Docker environments, browsing docs, and opening pull requests.

- **[VSCodium (`VSCodium/vscodium`) & Code-Server (`coder/code-server`)](https://github.com)**  
  Telemetry-free open-source VS Code builds and browser-accessible cloud IDE servers enabling consistent, zero-setup enterprise development environments.

- **[Podman (`containers/podman`) & Rancher Desktop (`rancher-sandbox/rancher-desktop`)](https://github.com)**  
  Daemonless, rootless, OCI-compliant open-source container engines and Kubernetes desktop suites serving as drop-in alternatives to Docker Engine and Docker Desktop.

- **[Backstage (`backstage/backstage`)](https://github.com)**  
  CNCF open-source framework created by Spotify for building Internal Developer Portals uniting service catalogs, golden-path scaffolder templates, TechDocs, and plugin ecosystems.

- **[Plane (`makeplane/plane`)](https://github.com)**  
  Modern, open-source Linear and Jira alternative featuring fast issue tracking, cycles/sprints, modules, markdown pages, and GitHub/Slack integrations.

- **[Huly (`hcengineering/platform`)](https://github.com)**  
  All-in-one open-source productivity and engineering workspace combining Linear-style issue tracking, Slack-like team chat, Notion-like docs, and GitHub synchronization.

- **[Woodpecker CI (`woodpecker-ci/woodpecker`) & Dagger (`dagger/dagger`)](https://github.com)**  
  Modern open-source container-native CI/CD engine and programmable CI/CD-as-Code SDK allowing developers to run identical containerized pipelines locally and in CI.

- **[Argo CD (`argoproj/argo-cd`) & Flux CD (`fluxcd/flux2`)](https://github.com)**  
  CNCF graduated declarative GitOps continuous delivery engines continuously reconciling Kubernetes clusters and cloud infrastructure with Git repositories.

- **[Coder (`coder/coder`) & DevPod (`loft-sh/devpod`)](https://github.com)**  
  Open-source Cloud Development Environment (CDE) platforms provisioning reproducible, Terraform/DevContainer-defined remote workspaces across Kubernetes, VMs, and cloud providers.

- **[harbor (`goharbor/harbor`)](https://github.com)**  
  CNCF graduated open-source cloud-native artifact registry storing, signing (`Cosign`), and vulnerability-scanning (`Trivy`) OCI container images and Helm charts.

- **[SonarQube Community (`SonarSource/sonarqube`) & Semgrep (`semgrep/semgrep`)](https://github.com)**  
  Industry-standard open-source static application security testing (SAST) and code quality analyzers catching bugs, security flaws, and anti-patterns in pull requests.

- **[Doppler / Infisical (`Infisical/infisical`)](https://github.com)**  
  Modern open-source secrets management and developer `.env` synchronization platform delivering secrets securely across local machines, CI/CD pipelines, and Kubernetes.

### Additional Strong Open-Source Options
