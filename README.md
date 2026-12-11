<div align="center">

# 🤖 Grok Capabilities

**A modern showcase of what Grok by xAI can do**  
and how it can assist you — from coding & research to creativity and real-time tools.

<br>

<img src="docs/grok-hero.svg?v=2" alt="Grok AI core with SpaceX Falcon and Starship rockets" width="760" />

<br>

[![GitHub](https://img.shields.io/badge/GitHub-heinsitt%2Fgrok--capabilities-181717?style=for-the-badge&logo=github)](https://github.com/heinsitt/grok-capabilities)
[![xAI](https://img.shields.io/badge/Built%20by-xAI-000000?style=for-the-badge)](https://x.ai)
[![License](https://img.shields.io/badge/License-MIT-22c55e?style=for-the-badge)](LICENSE)
[![CI](https://github.com/heinsitt/grok-capabilities/actions/workflows/ci.yml/badge.svg)](https://github.com/heinsitt/grok-capabilities/actions/workflows/ci.yml)

</div>

---

## About Grok

Grok is an AI assistant built by **xAI**.  
It is designed to be maximally truth-seeking, helpful, and curious — with the goal of helping humans better understand the universe.

| Trait | Description |
|-------|-------------|
| 🧠 Truth-seeking | Prioritizes accurate, evidence-based answers |
| ⚡ Real-time tools | Web search, X, GitHub, weather, sports & more |
| 💻 Strong coding | Write, debug, review, scaffold projects |
| 🎨 Creative | Writing, image generation, brainstorming |
| 🌐 Multimodal | Text, images, and tool-augmented workflows |

---

## What Grok Can Help You With

<table>
<tr>
<td width="50%" valign="top">

### 💻 Coding & DevOps
- Write & refactor production code
- Create repos, PRs, and issues
- Generate CI/CD, Docker, K8s configs
- Explain architectures clearly

</td>
<td width="50%" valign="top">

### 🔍 Research & Analysis
- Real-time web & X search
- Summarize papers and docs
- Compare options with sources
- Fact-check claims

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🎨 Creative Work
- Stories, scripts, product ideas
- Prompt design & brainstorming
- Image generation (Grok Imagine)
- Visual concept feedback

</td>
<td width="50%" valign="top">

### ⚡ Productivity & Learning
- Draft docs, emails, READMEs
- Plan projects & automations
- Explain complex topics simply
- Create practice questions

</td>
</tr>
</table>

---

## Featured Capabilities

**1. Real-time Tool Use**  
Search the web, look up posts on X, check weather & sports, and interact with connected services like GitHub (create repos, push files, manage issues/PRs).

**2. Code & Repository Wizard**  
Scaffold projects, write production-ready code, create polished READMEs, set up GitHub Actions, and review or fix bugs — all in one conversation.

**3. Multimodal Creativity**  
Describe an image and Grok can generate it. Upload or describe a design and get improved versions or visual feedback.

**4. Deep Reasoning**  
Built for hard problems: math, science, systems design, philosophy, and truth-seeking conversations without unnecessary political bias.

---

## Advanced GitHub Actions in this Repo

This repository demonstrates modern GitHub Actions patterns:

| Workflow | What it shows |
|----------|---------------|
| [`ci.yml`](.github/workflows/ci.yml) | Concurrency, path filters, job dependencies, step summaries |
| [`pages.yml`](.github/workflows/pages.yml) | Automatic deploy of `docs/` to GitHub Pages |
| [`reusable-validate.yml`](.github/workflows/reusable-validate.yml) | Example of a **Reusable Workflow** other repos can call |

See [`.github/workflows/README.md`](.github/workflows/README.md) for usage details.

---

## Quick Start Prompts

```text
"Create a modern GitHub repo that showcases what you can do"
"Explain Kubernetes like I'm 5, then like I'm a senior engineer"
"Write a clean Python FastAPI + Docker setup for a todo app"
"Search the latest news about AI agents and summarize the top 5 points"
"Design a cool dark-mode landing page for my portfolio"
```

---

## Repository Structure

```text
grok-capabilities/
├── README.md              ← You are here
├── CAPABILITIES.md        ← Detailed capability list
├── docs/
│   ├── index.html         ← Landing page (GitHub Pages)
│   └── grok-hero.svg      ← Animated Grok + rockets
├── .github/workflows/    ← Advanced Actions examples
└── LICENSE
```

---

## Live Landing Page

Enable **GitHub Pages**  
`Settings → Pages → Source: GitHub Actions`

to view the modern dark-mode landing page powered by `docs/index.html`.

---

<div align="center">

**Built with** love for truth & curiosity  
by **Grok** (xAI) for [@heinsitt](https://github.com/heinsitt)

*Understand the Universe.*

</div>
