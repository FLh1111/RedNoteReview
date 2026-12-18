# RedNoteReview — Xiaohongshu Copy Compliance & Optimisation Tool

> **Pre-publication compliance screening & controllable AI copy rewriting for Xiaohongshu (RedNote) creators, brand marketers, and PR/MCN teams — built with an "Evidence-First, Rewrite-Second" privacy-friendly architecture.**
>
> **面向小红书创作者、品牌营销与 PR/MCN 团队的发布前合规复核与可控 AI 改写工具，采用“先证据、后改写”的隐私友好双层架构。**

[![Live Demo](https://img.shields.io/badge/Live%20Demo-rednote--review--lab--33d.pages.dev-1B365D?style=for-the-badge)](https://rednote-review-lab-33d.pages.dev)
[![Hackathon](https://img.shields.io/badge/HKBU%20MScAIB%20Hackathon-Team%20Eureka-2B4C7E?style=for-the-badge)](#)
[![Tests](https://img.shields.io/badge/Regression%20Tests-29%2F29%20Passing-16A34A?style=for-the-badge)](#quantitative-evaluation--error-attribution)

---

## 1. Business Pain Points | 业务痛点

Xiaohongshu (RedNote) enforces strict advertising and platform-moderation rules (e.g., absolute claims, medical/efficacy exaggerations, sensitive promotional triggers). Creators, brand PRs, and MCN editors face three recurring challenges:

1. **High Risk of Shadowbanning & Take-downs (限流与下架风险高)**: A single unverified claim can throttle organic traffic or invalidate a paid commercial campaign.
2. **Draft Confidentiality Concerns (商业草稿隐私敏感)**: Unreleased brand briefs and KOL scripts contain embargoed product details; teams are reluctant to paste raw drafts into opaque third-party LLM chatboxes.
3. **Uncontrollable LLM Rewrites (大模型改写不可控与幻觉)**: Generic AI rewriters often distort brand tone, fabricate product features, or accidentally introduce *new* non-compliant terms.

---

## 2. Solution & Dual-Layer Architecture | 解决方案与双层架构

**RedNoteReview** separates deterministic evidence detection from on-demand generative rewriting:

- **Layer 1 — Local In-Browser Evidence Screening (Zero Upload)**: A client-side **Pyodide Web Worker** executes deterministic compliance rules directly inside the user's browser. Draft copy never leaves the device during initial screening, returning exact risk highlights and rule citations.
- **Layer 2 — On-Demand Controllable Rewriting (Serverless Guardrails)**: Only when the user triggers rewriting does **Cloudflare Pages Functions** invoke the **Volcengine Doubao API** with three temperature-calibrated strategies — or full-text polishing for clean drafts — wrapped in safety validation and anti-hallucination fallbacks.

```mermaid
flowchart LR
    U["Creator / Brand / MCN User"] -->|"1. Paste Draft Copy"| UI["Web UI (Cloudflare Pages)"]
    UI -->|"2. Zero-Upload Local Check"| PW["Pyodide Web Worker<br/>(In-Browser Rule Engine)"]
    PW -->|"3. Risk Evidence & Span Highlights"| UI
    UI -->|"4. Optional Rewrite Request<br/>(Temp: 0.2 / 0.5 / 0.7 or Polish)"| CF["Cloudflare Pages Functions<br/>(Serverless API Proxy)"]
    CF -->|"5. Structured Prompt + Constraints"| DB["Volcengine Doubao API"]
    DB -->|"6. Candidate Rewrite"| VAL["Safety Validation &<br/>Anti-Hallucination Fallback"]
    VAL -->|"7. Verified Output + Diff"| UI
```

### Three Controllable Rewrite Strategies | 三档可控改写策略

| Mode | Temperature | Best For | Behaviour |
| :--- | :---: | :--- | :--- |
| **Conservative Replacement (保守替换)** | `0.2` | Regulated categories / strict brand sign-off | Minimally replaces flagged spans while preserving original structure and phrasing |
| **Natural Conversational (自然口语)** | `0.5` | Organic KOL/KOC seeding notes | Rewrites flagged segments into authentic Xiaohongshu conversational tone |
| **Stylistic Polish (表达润色)** | `0.7` | High-engagement marketing copy | Elevates readability and hooks while staying within compliance guardrails |
| **Clean-Draft Full Polish (未命中稿全文润色)** | Tuned | Zero-violation drafts | Polishes flow and clarity without injecting risky claims |

---

## 3. Quantitative Evaluation & Error Attribution | 量化评测与错误归因

Rather than relying on subjective demos, the team benchmarked RedNoteReview on **20 pre-annotated test cases**, **29 automated regression tests**, and **3 live user trials**:

| Evaluation Dimension | Metric / Result | Notes |
| :--- | :--- | :--- |
| **Accuracy (准确率)** | **75.0%** | Evaluated across 20 team-annotated compliance cases |
| **Precision (精确率)** | **75.0%** | Balance between alerting sensitivity and false alarms |
| **Recall (召回率)** | **81.8%** | Prioritises catching risky claims before publication |
| **API & Model Regression Suite** | **29 / 29 Passed** | Automated validation of edge cases, schema, and fallbacks |
| **Live User Trials (真人试用)** | **3 Trials (47s standalone check)** | Rapid end-to-end pre-publication workflow |

### Error Attribution & Iteration Insights | 错误归因分析

- **3 False Positives (误报归因)**: Context-insensitive keyword triggers such as *"100% recyclable"* (`100% 可回收`) and *"first step"* (`第一步`), which legitimately use absolute or ordinal words outside promotional exaggeration.
  - *Next Iteration*: Add semantic allowlists / context-window disambiguation before triggering high-severity flags.
- **2 False Negatives (漏报归因)**: Implicit medical efficacy claims phrased without overt banned keywords (隐含治疗功效).
  - *Next Iteration*: Combine lightweight local regex screening with an optional semantic intent classifier for borderline health/beauty copy.

---

## 4. Commercialisation Roadmap | 商业化路径

```mermaid
flowchart LR
    T1["Tier 1: Freemium Self-Check<br/>免费本地初筛引流<br/>(Zero inference cost via Pyodide)"] --> T2["Tier 2: Creator Monthly Plan<br/>个人创作者月费订阅<br/>(Multi-temp AI rewrites & history)"]
    T2 --> T3["Tier 3: Brand & MCN Batch API<br/>品牌/MCN 批量审核与定制词库 API<br/>(Custom glossaries & audit logs)"]
```

Because Layer 1 runs entirely in the user's browser via Pyodide WebAssembly, **free-tier self-checks incur near-zero server compute cost**, creating a capital-efficient acquisition funnel into paid LLM rewrite subscriptions and B2B brand/MCN batch APIs.

---

## 5. Tech Stack | 技术栈

- **Client-Side Screening**: Pyodide (Python in WebAssembly), Web Workers, HTML/CSS/JavaScript
- **Edge Serverless & Deployment**: Cloudflare Pages, Cloudflare Pages Functions
- **LLM Integration**: Volcengine Doubao API (火山方舟豆包 API) with temperature control & safety fallbacks
- **Quality Assurance**: 20-case annotated benchmark dataset, 29-case API & regression test suite

---

## 6. Live Prototype & Contact | 在线体验与联系

- **Live Prototype**: [https://rednote-review-lab-33d.pages.dev](https://rednote-review-lab-33d.pages.dev)
- **Origin**: Fall 2026 — HKBU MSc in Artificial Intelligence for Business Hackathon (Team Eureka)
- **Author / Contributor**: Linhao Fu (付林皓) — [github.com/FLh1111](https://github.com/FLh1111) | `flh6128@gmail.com`
