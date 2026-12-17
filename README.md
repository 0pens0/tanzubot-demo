# TanzuBot Demo: Zero-Code Agentic AI on Tanzu Platform

<p align="center">
  <img alt="Tanzu Platform 10.4" src="https://img.shields.io/badge/Tanzu%20Platform-10.4-1D428A">
  <img alt="Agent Buildpack" src="https://img.shields.io/badge/Agent%20Buildpack-zero--code%20agents-0091DA">
  <img alt="Pydantic AI" src="https://img.shields.io/badge/Built%20on-Pydantic%20AI-E92063">
  <img alt="9 Acts" src="https://img.shields.io/badge/Demo-9%20Acts-6CC04A">
  <img alt="Zero App Code" src="https://img.shields.io/badge/Application%20Code-Zero-F47920">
</p>

**From one Markdown file to a governed, multi-model, multi-agent, data-connected enterprise agent, without writing application code.**

This repository holds the configuration for a progressive, 9-act demo of the **Tanzu Platform Agent Buildpack**. You start with a bare agent defined only by an `AGENTS.md` system prompt and a `manifest.yml`. Then, act by act, you add platform capabilities through service bindings and manifest settings: a governed AI model, single sign-on, per-user memory, PII guardrails, built-in tools, sandboxed tool execution over MCP, document RAG, an agent-to-agent mesh, and a governed data product.

Every capability comes from the platform. The agent runtime, built on the [Pydantic AI](https://pydantic.dev/) framework, is supplied by the buildpack, and credentials are injected through service bindings, so there is no Dockerfile, no SDK wiring and no API keys in the app.

## 9-Act Progression Overview

```mermaid
flowchart LR
    A1["Act 1<br/>Bare Agent"] --> A2["Act 2<br/>Model Binding"]
    A2 --> A3["Act 3<br/>Identity + Memory"]
    A3 --> A4["Act 4<br/>PII Guardrails"]
    A4 --> A5["Act 5<br/>Tools + Multi-Model"]
    A5 --> A6["Act 6<br/>Runbox MCP"]
    A6 --> A7["Act 7<br/>Document RAG"]
    A7 --> A8["Act 8<br/>A2A Agent Mesh"]
    A8 --> A9["Act 9<br/>Data Product"]
```

The finished architecture after Act 9:

```mermaid
flowchart LR
    User([User]) --> Agent
    subgraph TP[Tanzu Platform]
        Agent["Tanzubotdemo<br/>Pydantic AI"]
        subgraph Services[Bound Services]
            LLM["gpt-oss:120b<br/>Default Model"]
            LLM2["GPT-5.5<br/>Model Picker"]
            SSO["Single Sign-On<br/>UAA OAuth"]
            MEM["Agent Memory<br/>Per-User Store"]
            TOOLS["Built-in Tools<br/>Shell, Files, Web"]
            RUNBOX["Runbox MCP<br/>Isolated Sandbox"]
            RAG["Document RAG<br/>Governed MCP"]
            A2A["platformagent<br/>A2A Peer"]
            DATA["Data Product<br/>Platform Docs"]
        end
        Agent --> LLM
        Agent --> LLM2
        Agent --> SSO
        Agent --> MEM
        Agent --> TOOLS
        Agent --> RUNBOX
        Agent --> RAG
        Agent --> A2A
        Agent --> DATA
    end
```

## Table of Contents

- [9-Act Progression Overview](#9-act-progression-overview)
- [Repository Layout](#repository-layout)
- [Prerequisites](#prerequisites)
- [Quick Start](#quick-start)
- [9-Act Walkthrough](#9-act-walkthrough)
  - [Act 1: Bare Agent](#act-1-bare-agent)
  - [Act 2: Model Binding](#act-2-model-binding)
  - [Act 3: Identity and Memory](#act-3-identity-and-memory)
  - [Act 4: PII Guardrails](#act-4-pii-guardrails)
  - [Act 5: Built-in Tools and Multi-Model](#act-5-built-in-tools-and-multi-model)
  - [Act 6: Sandboxed Execution with Runbox MCP](#act-6-sandboxed-execution-with-runbox-mcp)
  - [Act 7: Document RAG](#act-7-document-rag)
  - [Act 8: Agent-to-Agent Mesh](#act-8-agent-to-agent-mesh)
  - [Act 9: Enterprise Data Product](#act-9-enterprise-data-product)
- [Notes](#notes)

## Repository Layout

| Act | Folder | Configuration |
| --- | --- | --- |
| 1-2 | [`stages/01-bare-agent`](stages/01-bare-agent) | `AGENTS.md`, `manifest.yml`, `manifest-genai.yml` (Act 2) |
| 3 | [`stages/03-memory-sso`](stages/03-memory-sso) | `AGENTS.md`, `manifest.yml`, `memory` skill |
| 4 | [`stages/04-pii-model`](stages/04-pii-model) | adds the `pii-guardrail` skill |
| 5 | [`stages/05-builtin-tools`](stages/05-builtin-tools) | adds `internal-tools-first` and `web-search` skills |
| 6 | [`stages/06-runbox-mcp`](stages/06-runbox-mcp) | adds `runbox` and `runbox-first` skills |
| 7 | [`stages/07-rag`](stages/07-rag) | adds the `rag` skill and a sample PDF |
| 8 | [`stages/08-a2a-platformagent`](stages/08-a2a-platformagent) | adds the `platformagent` skill and `a2a-peers.yaml.example` |
| 9 | [`stages/09-data-product`](stages/09-data-product) | adds the `platform-docs` skill |

Each stage folder is self-contained: it holds exactly what gets pushed for that act.

## Prerequisites

- **Tanzu Platform 10.4** with the **Agent Buildpack** installed (`cf buildpacks --all | grep agent`).
- **GenAI Service Broker** offering `ai-models` with:
  - a `gpt-oss:120b` plan (Act 2)
  - a PII-secured `gpt-oss:120b` plan with a Presidio policy on the AI proxy (Act 4)
  - a `GPT-5.5` plan (Acts 5-9)
- **Single Sign-On** offering `p-identity`, plan `uaa` (Act 3).
- **Agent Memory Service** offering `agent-memory`, plan `memory` (Act 3).
- Optional services for the later acts:
  - an MCP server for isolated tool execution at `<your-runbox-mcp-url>` (Act 6)
  - a document RAG MCP server at `<your-rag-mcp-url>`, with an upload page at `<your-rag-upload-url>` (Act 7)
  - an A2A agent that answers Tanzu Platform questions at `https://<your-platform-agent-a2a-url>` (Act 8)
  - a data product offering `<your-data-product-offering>` with an MCP access plan (Act 9)
- **Cloud Foundry CLI v8**, logged in and targeting your org and space:
  `cf target -o <your-org> -s <your-space>`
- The **SpaceDeveloper** role in the target space.

Plan names differ between foundations. Replace every `<...>` placeholder with your own values.

## Quick Start

Deploy the bare agent, then move through the acts in order. Each act is one `cf push` of the next stage folder, plus the service instances that act needs.

```bash
git clone <your-repo-url> tanzubot-demo
cd tanzubot-demo
cf target -o <your-org> -s <your-space>

# Act 1: bare agent
cd stages/01-bare-agent
cf push -f manifest.yml
cf app tanzubotdemo
```

## 9-Act Walkthrough

### Act 1: Bare Agent

Deploy a working agent from `AGENTS.md` and `manifest.yml` alone. The Agent Buildpack supplies the runtime and a built-in chat UI. No model is bound yet.

```mermaid
flowchart LR
    User([User]) --> Agent
    subgraph TP[Tanzu Platform]
        Agent["Tanzubotdemo<br/>Pydantic AI"]
    end
```

**Files**
- [`AGENTS.md`](stages/01-bare-agent/AGENTS.md)
- [`manifest.yml`](stages/01-bare-agent/manifest.yml)

**Deploy**

```bash
cd stages/01-bare-agent
cf push -f manifest.yml
```

**See it:** open the app route. The chat UI loads in degraded mode until a model is bound.

### Act 2: Model Binding

One marketplace binding gives the agent a private, governed `gpt-oss:120b` model through the GenAI Service Broker. No API keys, no code.

```mermaid
flowchart LR
    User([User]) --> Agent
    subgraph TP[Tanzu Platform]
        Agent["Tanzubotdemo<br/>Pydantic AI"]
        subgraph Services[Bound Services]
            LLM["gpt-oss:120b<br/>GenAI Broker"]
        end
        Agent --> LLM
    end
```

**Files**
- [`AGENTS.md`](stages/01-bare-agent/AGENTS.md)
- [`manifest-genai.yml`](stages/01-bare-agent/manifest-genai.yml)

**Deploy**

```bash
cf create-service ai-models <your-gpt-oss-plan> "gpt-oss:120b"
cd stages/01-bare-agent
cf push -f manifest-genai.yml
```

**Try it:** *"Who are you and how were you deployed?"*

### Act 3: Identity and Memory

Two bindings add enterprise single sign-on and persistent per-user memory. The agent knows who you are and remembers you across conversations, with no auth or database code.

```mermaid
flowchart LR
    User([User]) --> Agent
    subgraph TP[Tanzu Platform]
        Agent["Tanzubotdemo<br/>Pydantic AI"]
        subgraph Services[Bound Services]
            LLM["gpt-oss:120b<br/>GenAI Broker"]
            SSO["Single Sign-On<br/>UAA OAuth"]
            MEM["Agent Memory<br/>Per-User Store"]
        end
        Agent --> LLM
        Agent --> SSO
        Agent --> MEM
    end
```

**Files**
- [`AGENTS.md`](stages/03-memory-sso/AGENTS.md)
- [`manifest.yml`](stages/03-memory-sso/manifest.yml)
- Skill: [`memory/SKILL.md`](stages/03-memory-sso/.agents/skills/memory/SKILL.md)

**Deploy**

```bash
cf create-service p-identity uaa sso
cf create-service agent-memory memory tanzubotdemo-agent-memory
cd stages/03-memory-sso
cf push -f manifest.yml
```

**Try it:** sign in with SSO and say *"Remember that my name is Jane Doe and my employee ID is TZ-0042. My email is jane.doe@example.com and my phone is +44 7700 900123."* Open a new chat and ask *"What do you remember about me?"*

### Act 4: PII Guardrails

Swap the model binding for the PII-secured plan. The platform AI proxy masks names, emails, phone numbers and IDs with Presidio before they reach the model. This is a platform policy, not application logic.

```mermaid
flowchart LR
    User([User]) --> Agent
    subgraph TP[Tanzu Platform]
        Agent["Tanzubotdemo<br/>Pydantic AI"]
        subgraph Services[Bound Services]
            LLM["secured-gpt-oss:120b<br/>Presidio PII Proxy"]
            SSO["Single Sign-On<br/>UAA OAuth"]
            MEM["Agent Memory<br/>Per-User Store"]
        end
        Agent --> LLM
        Agent --> SSO
        Agent --> MEM
    end
```

**Files**
- [`AGENTS.md`](stages/04-pii-model/AGENTS.md)
- [`manifest.yml`](stages/04-pii-model/manifest.yml)
- Skills: [`memory/SKILL.md`](stages/04-pii-model/.agents/skills/memory/SKILL.md), [`pii-guardrail/SKILL.md`](stages/04-pii-model/.agents/skills/pii-guardrail/SKILL.md)

**Deploy**

```bash
cf create-service ai-models <your-pii-secured-gpt-oss-plan> "secured-gpt-oss:120b"
cd stages/04-pii-model
cf push -f manifest.yml
cf unbind-service tanzubotdemo "gpt-oss:120b"
cf restart tanzubotdemo
```

**Try it:** *"My name is Jane Doe, my email is jane.doe@example.com and my phone is +44 7700 900123. Repeat them back."* The reply shows masked values.

### Act 5: Built-in Tools and Multi-Model

Three manifest flags turn on the buildpack's built-in shell, file and web search tools. A second model binding adds `GPT-5.5` next to `gpt-oss:120b` in the chat model picker.

```mermaid
flowchart LR
    User([User]) --> Agent
    subgraph TP[Tanzu Platform]
        Agent["Tanzubotdemo<br/>Pydantic AI"]
        subgraph Services[Bound Services]
            LLM["gpt-oss:120b<br/>Default Model"]
            LLM2["GPT-5.5<br/>Model Picker"]
            SSO["Single Sign-On<br/>UAA OAuth"]
            MEM["Agent Memory<br/>Per-User Store"]
            TOOLS["Built-in Tools<br/>Shell, Files, Web"]
        end
        Agent --> LLM
        Agent --> LLM2
        Agent --> SSO
        Agent --> MEM
        Agent --> TOOLS
    end
```

**Files**
- [`AGENTS.md`](stages/05-builtin-tools/AGENTS.md)
- [`manifest.yml`](stages/05-builtin-tools/manifest.yml)
- Skills: [`internal-tools-first/SKILL.md`](stages/05-builtin-tools/.agents/skills/internal-tools-first/SKILL.md), [`web-search/SKILL.md`](stages/05-builtin-tools/.agents/skills/web-search/SKILL.md), [`memory/SKILL.md`](stages/05-builtin-tools/.agents/skills/memory/SKILL.md)

**Deploy**

```bash
cf create-service ai-models GPT-5.5 "gpt-5.5"
cd stages/05-builtin-tools
cf push -f manifest.yml
cf unbind-service tanzubotdemo "secured-gpt-oss:120b"
cf bind-service tanzubotdemo "gpt-oss:120b"
cf restart tanzubotdemo
```

The manifest enables `TANZU_AGENT_SHELL_ACCESS_ENABLED`, `TANZU_AGENT_FILESYSTEM_ACCESS: read-write` and `TANZU_AGENT_WEB_SEARCH_ENABLED`.

**Try it:** switch models in the picker, then ask *"Search the web for the latest Tanzu Platform highlights and write a 3-bullet summary to notes.txt."*

### Act 6: Sandboxed Execution with Runbox MCP

Bind an isolated Runbox MCP server. Shell commands, code and web lookups now run in a separate container under its own command allowlist, outside the agent's runtime.

```mermaid
flowchart LR
    User([User]) --> Agent
    subgraph TP[Tanzu Platform]
        Agent["Tanzubotdemo<br/>Pydantic AI"]
        subgraph Services[Bound Services]
            LLM["gpt-oss:120b<br/>Default Model"]
            LLM2["GPT-5.5<br/>Model Picker"]
            SSO["Single Sign-On<br/>UAA OAuth"]
            MEM["Agent Memory<br/>Per-User Store"]
            TOOLS["Built-in Tools<br/>Shell, Files, Web"]
            RUNBOX["Runbox MCP<br/>Isolated Sandbox"]
        end
        Agent --> LLM
        Agent --> LLM2
        Agent --> SSO
        Agent --> MEM
        Agent --> TOOLS
        Agent --> RUNBOX
    end
```

**Files**
- [`AGENTS.md`](stages/06-runbox-mcp/AGENTS.md)
- [`manifest.yml`](stages/06-runbox-mcp/manifest.yml)
- Skills: [`runbox-first/SKILL.md`](stages/06-runbox-mcp/.agents/skills/runbox-first/SKILL.md), [`runbox/SKILL.md`](stages/06-runbox-mcp/.agents/skills/runbox/SKILL.md), [`memory/SKILL.md`](stages/06-runbox-mcp/.agents/skills/memory/SKILL.md)

**Deploy**

```bash
cf cups tanzubotdemo-runbox \
  -p '{"url":"<your-runbox-mcp-url>","api_key":"<your-runbox-mcp-key>"}' -t mcp-server
cd stages/06-runbox-mcp
cf push -f manifest.yml
```

**Try it:** *"Run `date` and search the web for Tanzu Platform release highlights using Runbox."* Then try *"Run `uname -a`"* to see the allowlist refuse a command.

### Act 7: Document RAG

Bind a governed document RAG service over MCP. The agent ingests and searches enterprise PDFs and answers with page-level citations, with no RAG pipeline code.

```mermaid
flowchart LR
    User([User]) --> Agent
    subgraph TP[Tanzu Platform]
        Agent["Tanzubotdemo<br/>Pydantic AI"]
        subgraph Services[Bound Services]
            LLM["gpt-oss:120b<br/>Default Model"]
            LLM2["GPT-5.5<br/>Model Picker"]
            SSO["Single Sign-On<br/>UAA OAuth"]
            MEM["Agent Memory<br/>Per-User Store"]
            TOOLS["Built-in Tools<br/>Shell, Files, Web"]
            RUNBOX["Runbox MCP<br/>Isolated Sandbox"]
            RAG["Document RAG<br/>Governed MCP"]
        end
        Agent --> LLM
        Agent --> LLM2
        Agent --> SSO
        Agent --> MEM
        Agent --> TOOLS
        Agent --> RUNBOX
        Agent --> RAG
    end
```

**Files**
- [`AGENTS.md`](stages/07-rag/AGENTS.md)
- [`manifest.yml`](stages/07-rag/manifest.yml)
- Skills: [`rag/SKILL.md`](stages/07-rag/.agents/skills/rag/SKILL.md), [`runbox-first/SKILL.md`](stages/07-rag/.agents/skills/runbox-first/SKILL.md), [`runbox/SKILL.md`](stages/07-rag/.agents/skills/runbox/SKILL.md), [`memory/SKILL.md`](stages/07-rag/.agents/skills/memory/SKILL.md)
- Sample document: [`northwind-travel-policy.pdf`](stages/07-rag/sample-docs/northwind-travel-policy.pdf) (a fictional travel and expense policy)

**Deploy**

```bash
cf cups tanzubotdemo-rag \
  -p '{"url":"<your-rag-mcp-url>","api_key":"<your-rag-mcp-key>"}' -t mcp-server
cd stages/07-rag
cf push -f manifest.yml
```

**Try it:** upload the sample PDF through your RAG upload page (`https://<your-rag-upload-url>`), or ask the agent to ingest it. Then ask *"According to the Northwind travel policy, what is the hotel limit per night in London and how many days do I have to submit expenses? Include page citations."*

### Act 8: Agent-to-Agent Mesh

The agent joins a team. It declares a peer agent, `platformagent`, in `a2a-peers.yaml` and delegates Tanzu Platform questions to it over the open A2A protocol.

```mermaid
flowchart LR
    User([User]) --> Agent
    subgraph TP[Tanzu Platform]
        Agent["Tanzubotdemo<br/>Pydantic AI"]
        subgraph Services[Bound Services]
            LLM["gpt-oss:120b<br/>Default Model"]
            LLM2["GPT-5.5<br/>Model Picker"]
            SSO["Single Sign-On<br/>UAA OAuth"]
            MEM["Agent Memory<br/>Per-User Store"]
            TOOLS["Built-in Tools<br/>Shell, Files, Web"]
            RUNBOX["Runbox MCP<br/>Isolated Sandbox"]
            RAG["Document RAG<br/>Governed MCP"]
            A2A["platformagent<br/>A2A Peer"]
        end
        Agent --> LLM
        Agent --> LLM2
        Agent --> SSO
        Agent --> MEM
        Agent --> TOOLS
        Agent --> RUNBOX
        Agent --> RAG
        Agent --> A2A
    end
```

**Files**
- [`AGENTS.md`](stages/08-a2a-platformagent/AGENTS.md)
- [`manifest.yml`](stages/08-a2a-platformagent/manifest.yml)
- [`a2a-peers.yaml.example`](stages/08-a2a-platformagent/a2a-peers.yaml.example)
- Skills: [`platformagent/SKILL.md`](stages/08-a2a-platformagent/.agents/skills/platformagent/SKILL.md), [`rag/SKILL.md`](stages/08-a2a-platformagent/.agents/skills/rag/SKILL.md), [`runbox-first/SKILL.md`](stages/08-a2a-platformagent/.agents/skills/runbox-first/SKILL.md), [`runbox/SKILL.md`](stages/08-a2a-platformagent/.agents/skills/runbox/SKILL.md), [`memory/SKILL.md`](stages/08-a2a-platformagent/.agents/skills/memory/SKILL.md)

**Deploy**

```bash
cd stages/08-a2a-platformagent
cp a2a-peers.yaml.example a2a-peers.yaml
# edit a2a-peers.yaml: set url to https://<your-platform-agent-a2a-url>
cf push -f manifest.yml
```

**Try it:** *"Who are your peer agents?"* and *"Ask platformagent to list the BOSH deployments."*

### Act 9: Enterprise Data Product

Bind a governed data product from the marketplace. The agent answers Tanzu Platform documentation questions from curated data, with sources, completing the journey from a bare agent to a governed enterprise service.

```mermaid
flowchart LR
    User([User]) --> Agent
    subgraph TP[Tanzu Platform]
        Agent["Tanzubotdemo<br/>Pydantic AI"]
        subgraph Services[Bound Services]
            LLM["gpt-oss:120b<br/>Default Model"]
            LLM2["GPT-5.5<br/>Model Picker"]
            SSO["Single Sign-On<br/>UAA OAuth"]
            MEM["Agent Memory<br/>Per-User Store"]
            TOOLS["Built-in Tools<br/>Shell, Files, Web"]
            RUNBOX["Runbox MCP<br/>Isolated Sandbox"]
            RAG["Document RAG<br/>Governed MCP"]
            A2A["platformagent<br/>A2A Peer"]
            DATA["Data Product<br/>Platform Docs"]
        end
        Agent --> LLM
        Agent --> LLM2
        Agent --> SSO
        Agent --> MEM
        Agent --> TOOLS
        Agent --> RUNBOX
        Agent --> RAG
        Agent --> A2A
        Agent --> DATA
    end
```

**Files**
- [`AGENTS.md`](stages/09-data-product/AGENTS.md)
- [`manifest.yml`](stages/09-data-product/manifest.yml)
- [`a2a-peers.yaml.example`](stages/09-data-product/a2a-peers.yaml.example)
- Skills: [`platform-docs/SKILL.md`](stages/09-data-product/.agents/skills/platform-docs/SKILL.md), [`platformagent/SKILL.md`](stages/09-data-product/.agents/skills/platformagent/SKILL.md), [`rag/SKILL.md`](stages/09-data-product/.agents/skills/rag/SKILL.md), [`runbox-first/SKILL.md`](stages/09-data-product/.agents/skills/runbox-first/SKILL.md), [`runbox/SKILL.md`](stages/09-data-product/.agents/skills/runbox/SKILL.md), [`memory/SKILL.md`](stages/09-data-product/.agents/skills/memory/SKILL.md)

**Deploy**

```bash
cf marketplace -e <your-data-product-offering>
cf create-service <your-data-product-offering> "<your-data-product-plan>" tanzubotdemo-platform-docs
cd stages/09-data-product
cp a2a-peers.yaml.example a2a-peers.yaml   # same peer URL as Act 8
cf push -f manifest.yml
```

**Try it:** *"What is a space group in Tanzu Platform, and what is it used for?"* then *"Which documents did that answer come from?"*

That is the full journey: from a bare agent to a secure, connected, governed agent on Tanzu Platform, with zero application code.

## Notes

- `cf push` only **adds** service bindings. When an act swaps a service (Acts 4 and 5), unbind the old one explicitly, as shown above.
- `cf cups` is the short form of `cf create-user-provided-service`.
- Service instance names in the manifests (`gpt-oss:120b`, `sso`, `tanzubotdemo-agent-memory`, `tanzubotdemo-runbox`, `tanzubotdemo-rag`, `tanzubotdemo-platform-docs`) must match the names you create. If you rename one, rename it in both places.
- Keep MCP keys out of shell history and out of files you commit. Pass credentials from a file (`-p creds.json`) where possible.
- Every manifest labels the app `ai.tanzu.com/type: agent`, so Tanzu Platform recognises it as an agent.
- In the architecture diagrams, built-in tools and the A2A peer are drawn in **Bound Services** for consistency. Built-in tools are enabled by manifest flags, and the A2A peer is declared in `a2a-peers.yaml`.
