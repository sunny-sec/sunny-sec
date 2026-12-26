<div align="center">

# Hi, I'm Sunny (孙炜烁) 👋

**Enterprise AI Delivery Consultant · Forward Deployed Engineer**

*Private LLM Deployment · Deterministic Guardrails · Runtime Agent Governance*

[![Portfolio](https://img.shields.io/badge/Portfolio-sunny--portfolio-0F172A?style=for-the-badge&logo=githubpages&logoColor=white)](https://sun-rise-dev.github.io/sunny-portfolio/)
[![rag-gate Demo](https://img.shields.io/badge/Live_Demo-rag--gate-0284C7?style=for-the-badge&logo=googlechrome&logoColor=white)](https://sun-rise-dev.github.io/rag-gate/)
[![oversight-gate Demo](https://img.shields.io/badge/Live_Demo-oversight--gate-16A34A?style=for-the-badge)](https://sun-rise-dev.github.io/oversight-gate/)
[![GitHub](https://img.shields.io/badge/GitHub-Sun--rise--dev-475569?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Sun-rise-dev)

</div>

---

> **Core Engineering Principle**
>
> **Draw a hard line between what belongs to AI and what must stay deterministic.**
> Because an LLM doing arithmetic, permission checks, or unverified compliance logic gives you an output that *looks* right — right up until the first real audit fails.

---

### Full-Lifecycle AI Security & Governance Stack

I build lightweight, zero-intrusion open-source tools covering every boundary where enterprise AI and autonomous agents fail in production — from **before you install a skill** to **live runtime governance**:

```mermaid
flowchart LR
    S1["1. Pre-Install<br/><b>skill-guard</b><br/>Static Audit & Permissions"]
    S2["2. Pre-Launch<br/><b>rag-gate</b><br/>Acceptance & Sign-Off Gate"]
    S3["3. Runtime<br/><b>oversight-gate</b><br/>Taint Tracking & Hooks"]
    S4["4. Control Plane<br/><b>gateplane</b><br/>Dify / RAGFlow L3 Proxy"]

    S1 -->|"Safe Skills & MCP"| S2
    S2 -->|"GO / NO-GO Report"| S3
    S3 -->|"ALLOW / ASK / DENY"| S4
```

---

### Open-Source Projects

<table>
  <tr>
    <th align="left" width="20%">Project</th>
    <th align="left" width="16%">Stage & Stack</th>
    <th align="left" width="46%">What It Solves</th>
    <th align="left" width="18%">Links</th>
  </tr>
  <tr>
    <td>
      <a href="https://github.com/Sun-rise-dev/gateplane"><b>gateplane</b></a><br/>
      <a href="https://github.com/Sun-rise-dev/gateplane/actions/workflows/ci.yml"><img src="https://github.com/Sun-rise-dev/gateplane/actions/workflows/ci.yml/badge.svg" alt="CI"/></a>
    </td>
    <td>
      <b>L3 Control Plane</b><br/>
      <sub>Python · React 19 · TS</sub>
    </td>
    <td>
      Zero-intrusion KnowledgeOps & runtime governance control plane (<code>:8900</code>) for self-hosted <b>Dify & RAGFlow</b> — release gate, northbound chat proxy (RBAC + PII masking), southbound MCP gateway (taint tracking + Feishu HITL), and SHA-256 tamper-evident audit ledger.
    </td>
    <td>
      <a href="https://github.com/Sun-rise-dev/gateplane">Repo</a> · <a href="https://github.com/Sun-rise-dev/gateplane/blob/main/README_CN.md">中文文档</a><br/>
      <a href="https://github.com/Sun-rise-dev/gateplane/blob/main/docs/ARCHITECTURE.md">Architecture</a>
    </td>
  </tr>
  <tr>
    <td>
      <a href="https://github.com/Sun-rise-dev/oversight-gate"><b>oversight-gate</b></a><br/>
      <a href="https://github.com/Sun-rise-dev/oversight-gate/actions/workflows/ci.yml"><img src="https://github.com/Sun-rise-dev/oversight-gate/actions/workflows/ci.yml/badge.svg" alt="CI"/></a>
    </td>
    <td>
      <b>Runtime Oversight</b><br/>
      <sub>Pure Python · MCP</sub>
    </td>
    <td>
      Stateful neuro-symbolic runtime security oversight CLI, <b>Claude Code Hook</b>, and MCP <code>stdio</code> proxy. Three-tier <code>ALLOW / ASK / DENY</code> cascading circuit defending against multi-step indirect prompt injection (IPI) and malicious supply-chain installs via Google <code>deps.dev</code>.
    </td>
    <td>
      <a href="https://github.com/Sun-rise-dev/oversight-gate">Repo</a> · <a href="https://github.com/Sun-rise-dev/oversight-gate/blob/main/README_CN.md">中文文档</a><br/>
      <a href="https://sun-rise-dev.github.io/oversight-gate/">Live Demo</a> · <a href="https://sun-rise-dev.github.io/oversight-gate/en/bench.html">Benchmark</a><br/>
      <a href="https://sun-rise-dev.github.io/oversight-gate/zh/attack_report.html">污点图报告</a>
    </td>
  </tr>
  <tr>
    <td>
      <a href="https://github.com/Sun-rise-dev/rag-gate"><b>rag-gate</b></a><br/>
      <a href="https://github.com/Sun-rise-dev/rag-gate/actions/workflows/ci.yml"><img src="https://github.com/Sun-rise-dev/rag-gate/actions/workflows/ci.yml/badge.svg" alt="CI"/></a>
    </td>
    <td>
      <b>Pre-Launch Gate</b><br/>
      <sub>Pure Python (6 deps)</sub>
    </td>
    <td>
      Deterministic acceptance & risk gate CLI for enterprise RAG/Agents — zero-LLM L1 redlines (RBAC isolation, CN+Global PII checksum/Luhn redaction, grounding, unknown refusal), <code>PrivacyEgressGuard</code> for cloud L2 judges, and zero-CDN interactive <code>GO / NO-GO / PENDING_REVIEW</code> HTML sign-off.
    </td>
    <td>
      <a href="https://github.com/Sun-rise-dev/rag-gate">Repo</a> · <a href="https://github.com/Sun-rise-dev/rag-gate/blob/main/README_CN.md">中文文档</a><br/>
      <a href="https://sun-rise-dev.github.io/rag-gate/">Live Demo</a>
    </td>
  </tr>
  <tr>
    <td>
      <a href="https://github.com/Sun-rise-dev/skill-guard"><b>skill-guard</b></a><br/>
      <a href="https://github.com/Sun-rise-dev/skill-guard/actions/workflows/ci.yml"><img src="https://github.com/Sun-rise-dev/skill-guard/actions/workflows/ci.yml/badge.svg" alt="CI"/></a>
    </td>
    <td>
      <b>Pre-Install Audit</b><br/>
      <sub>TypeScript (0 deps)</sub>
    </td>
    <td>
      Zero-dependency static security auditor & permission manifest generator for AI Agent Skills (<code>SKILL.md</code>), Cursor Rules (<code>.mdc</code>), and MCP configs — runs 100% locally with zero network requests to catch secret leaks, <code>curl | bash</code>, and evasion prompts before install.
    </td>
    <td>
      <a href="https://github.com/Sun-rise-dev/skill-guard">Repo</a> · <a href="https://github.com/Sun-rise-dev/skill-guard/blob/main/README_zh.md">中文文档</a>
    </td>
  </tr>
</table>

<details>
<summary><b>⚡ Quick Tryout (zero setup)</b></summary>

<br/>

```bash
# 1. Audit all globally installed Agent Skills & MCP configs locally
npx github:Sun-rise-dev/skill-guard --global

# 2. Run the built-in enterprise RAG acceptance sandbox
uvx rag-gate demo --lang zh --scenario baseline
```

</details>

---

### Tech Stack & Delivery Focus

**Private AI & Orchestration**

![Linux](https://img.shields.io/badge/Linux_%2F_WSL2-FCC624?style=flat-square&logo=linux&logoColor=black)
![Docker](https://img.shields.io/badge/Docker_%2F_CUDA-2496ED?style=flat-square&logo=docker&logoColor=white)
![vLLM](https://img.shields.io/badge/vLLM-0F172A?style=flat-square)
![Ollama](https://img.shields.io/badge/Ollama-1E293B?style=flat-square)
![LiteLLM](https://img.shields.io/badge/LiteLLM-334155?style=flat-square)
![Dify](https://img.shields.io/badge/Dify-1C64F2?style=flat-square)
![RAGFlow](https://img.shields.io/badge/RAGFlow-0284C7?style=flat-square)

**Engineering & Governance**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React 19](https://img.shields.io/badge/React_19-0284C7?style=flat-square&logo=react&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=white)
![MCP](https://img.shields.io/badge/Model_Context_Protocol-0F172A?style=flat-square)

**Delivery Standards**
- Multi-role RBAC isolation verification & canary-token probing
- Zero-hardware local PII masking & strict cloud-egress boundaries
- Golden-set quantitative acceptance & source-document conflict attribution
- Tamper-evident audit chains, HITL escalation, and business-pipeline monitoring

---

<div align="center">

📖 **Portfolio & Enterprise Case Studies** → [sun-rise-dev.github.io/sunny-portfolio](https://sun-rise-dev.github.io/sunny-portfolio/)

<sub>Ship AI that survives audits — not just demos.</sub>

</div>
