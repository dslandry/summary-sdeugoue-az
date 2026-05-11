# Gruinard Project Overview

## Purpose

**Gruinard** is an AWS Security platform for securely storing, retrieving, and analyzing malware samples. It provides:
- Encrypted malware sample repository
- Automated multi-analyzer pipeline (VirusTotal, VMRay, ByteBox, Unpacker)
- On-demand isolated sandbox VMs for hands-on analysis
- React web UI at `gruinard.security.aws.dev`
- Python client SDK for programmatic access

**Ownership**: AWS IT Security Operational Research (OpRes) / CorpSec team

---

## Build System

- **Brazil** workspace with `brazilpython` and `cdk-build` build systems
- **Version Set**: `AWS-Gruinard/development`
- **Pipeline**: [AWS-Gruinard](https://pipelines.amazon.com/pipelines/AWS-Gruinard)
- **Stages**: Beta → Gamma → Prod (all us-west-2)

---

## Top-Level Directories

| Directory | Purpose |
|-----------|---------|
| `src/` | All source packages (8 packages) |
| `build/` | Brazil build artifacts per package |
| `env/` | Brazil runtime environments (BrazilPython, NodeJS, CDKBuild, NpmPrettyMuch) |
| `logs/` | Build/trace logs per package |
| `.brazil/` | Brazil workspace metadata (locks, logs) |
| `.bemol/` | IDE integration (Python LSP configs) |
| `.agent/` | AI agent state (skipper conversations/memory) |
| `.clinerules/` | Project structure guide for AI assistants |
| `.builder-mcp/` | Builder MCP configuration |
| `release-info/` | Version set release info |

---

## Packages (in `src/`)

| Package | Language | Build System | Purpose |
|---------|----------|--------------|---------|
| `AWS_Gruinard` | Python | brazilpython | Core backend — Lambda handlers, DynamoDB models, business logic |
| `AWS_GruinardCDK` | TypeScript | cdk-build (CDK 4.x, Node 18) | Infrastructure as Code — all stacks, constructs, pipeline |
| `AWS_Gruinard_Frontend` | TypeScript (React/Vite) | npm (NpmPrettyMuch) | Web UI (Cloudscape SPA on CloudFront) |
| `AWS_Gruinard_Client` | Python | brazilpython | Client SDK — GruinardAnywhereClient, GruinardCorpClient |
| `AWS_GruinardTests` | Python | brazilpython | Hydra integration tests |
| `AWS_Gruinard_SandboxCDK` | TypeScript | cdk-build | Sandbox-specific CDK infrastructure |
| `CorpSec-Yara` | YARA rules | NoOpBuild | Malware detection rules (TLP:AMBER+STRICT) |
| `SdeugoueGruinardKnowledge` | Markdown | NoOpBuild | Architecture docs, discussion notes, knowledge base |

---

## Key Config Files

| File | Purpose |
|------|---------|
| `packageInfo` | Brazil workspace definition (all 8 packages) |
| `src/AWS_Gruinard/Config` | Python Lambda package config (brazilpython, dependencies) |
| `src/AWS_GruinardCDK/Config` | CDK package config (cdk-build 4.x, NodeJS 18) |
| `src/AWS_GruinardCDK/package.json` | NPM dependencies for CDK |
| `src/AWS_GruinardCDK/tsconfig.json` | TypeScript config for CDK |
| `src/AWS_Gruinard_Frontend/Config` | Frontend Brazil config |
| `src/AWS_Gruinard_Frontend/package.json` | NPM dependencies for React frontend |
| `src/AWS_Gruinard_Frontend/vite.config.ts` | Vite bundler config |
| `src/AWS_Gruinard/pyproject.toml` | Python project metadata |
| `src/AWS_Gruinard/setup.cfg` | Python package setup (flake8, mypy, isort, black) |
| `src/AWS_Gruinard_Client/Config` | Client SDK Brazil config |
| `src/AWS_Gruinard_SandboxCDK/Config` | Sandbox CDK config |

---

## Programming Languages

- **Python** — Backend Lambdas, Client SDK, Integration Tests
- **TypeScript** — CDK infrastructure, React frontend
- **YARA** — Malware detection rules

---

## Key Documentation

| File | Content |
|------|---------|
| `src/SdeugoueGruinardKnowledge/ARCHITECTURE.md` | Comprehensive 53KB architecture doc (accounts, infra, workflows) |
| `src/SdeugoueGruinardKnowledge/GruinardState.md` | Current project state |
| `src/AWS_Gruinard/README.md` | Lambda package usage guide |
| `src/AWS_GruinardCDK/README.md` | CDK development guide |
| `src/AWS_Gruinard_Client/DEVELOPMENT.md` | Client SDK development guide |
| `src/CorpSec-Yara/README.md` | YARA rules structure and TLP classification |
| `.clinerules/gruinard-structure.md` | Project navigation guide for AI tools |

---

## Architecture Highlights

- **API Gateway** → Lambda handlers → DynamoDB/S3/OpenSearch
- **Analysis Pipeline**: S3 upload → SNS → Dispatcher → Analyzers (VT, VMRay, ByteBox, Unpacker)
- **Sandbox**: Cross-account EC2 provisioning via CloudFormation
- **Auth**: Midway + Cognito + BRASS/Bindle authorization
- **Frontend**: CloudFront → S3 (React/Cloudscape SPA)
- **Accounts**: Separate accounts for service (beta/gamma/prod), sandbox execution, image building, ByteBox
