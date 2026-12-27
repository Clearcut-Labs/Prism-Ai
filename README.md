# Prism AI

A Windows-first research and academic writing workspace, built by Clearcut Labs.

<p align="center">
  <img src="prism-banner.jpg" width="100%" alt="Prism AI brand banner">
</p>

<p align="center">
  <a href="https://github.com/clearcut-labs/Prism-Ai/releases/latest"><img src="https://img.shields.io/badge/Release-v3.2.0-7c3aed?style=flat-square" alt="Release v3.2.0"></a>
  <a href="https://clearcut-labs.github.io/Prism-Ai/browser-demo.html"><img src="https://img.shields.io/badge/Demo-Browser_Workspace-0284c7?style=flat-square" alt="Browser Demo"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-10b981?style=flat-square" alt="MIT License"></a>
  <a href="docs/README.md"><img src="https://img.shields.io/badge/Docs-Handbook-db2777?style=flat-square" alt="Handbook"></a>
</p>

> latest published Windows release documented in this README is **v3.2.0**. Verify the installer against the published [SHA256SUMS](SHA256SUMS) file before running it. The SHA-256 digest is `dccb7877a81dcfbeb321e5b5335ee0daee1dcdfda44bbbc1572e9465ec35045f`.

<p align="center">
  <a href="#demo">Demo</a> •
  <a href="#quickstart">Quickstart</a> •
  <a href="#architecture">Architecture</a> •
  <a href="#modes--capabilities">Modes</a> •
  <a href="#documentation">Docs</a>
</p>

---

## Demo

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=15&duration=2800&pause=1000&color=A78BFA&center=true&vCenter=true&width=720&lines=%3E+prism+chat+--project+literature-review+%28Ollama%3A+local%29;%3E+prism+studio+open+paper.tex+%2B+references.bib;%3E+tectonic+compile+paper.tex+%E2%86%92+paper.pdf+%280+errors%29" alt="Prism AI workflow terminal demo">
</p>

<table>
  <tr>
    <td width="50%" valign="top">
      <p align="center"><strong>Prism Chat</strong></p>
      <a href="https://clearcut-labs.github.io/Prism-Ai/workspace.html?mode=chat">
        <img src="assets/identity/prism-chat-browser-preview.png" width="100%" alt="Prism Chat sample-mode browser preview showing research projects, conversation, and notes">
      </a>
      <p align="center"><sub>Projects, conversations, source notes, and Markdown drafts.</sub></p>
    </td>
    <td width="50%" valign="top">
      <p align="center"><strong>Prism Studio</strong></p>
      <a href="https://clearcut-labs.github.io/Prism-Ai/workspace.html?mode=studio">
        <img src="assets/identity/prism-studio-browser-preview.png" width="100%" alt="Prism Studio sample-mode browser preview showing LaTeX writing and document tools">
      </a>
      <p align="center"><sub>LaTeX papers, presentations, references, and PDF workflow.</sub></p>
    </td>
  </tr>
</table>

<p align="center"><em>Both images show sample-mode browser previews, not screenshots of the packaged Windows applications. Click either preview to explore that browser workflow.</em></p>

---

## Install Prism AI for Windows

Download the published installer from the [latest GitHub release](https://github.com/Clearcut-Labs/Prism-Ai/releases/latest). Before running it, download and inspect the pinned PowerShell helper:

```powershell
$script = Join-Path $env:TEMP "install-prism-ai.ps1"
Invoke-WebRequest -Uri "https://raw.githubusercontent.com/Clearcut-Labs/Prism-Ai/Main/scripts/install.ps1" -OutFile $script
Get-Content $script
```

Only after reviewing the script, run it:

```powershell
& $script
```

The helper verifies the published SHA-256 digest before installation. You can also compare the installer against [SHA256SUMS](SHA256SUMS) yourself.

---

## Modes & Capabilities

| Mode / Surface | What It Does | AI Backend | Persistence | Best For |
| --- | --- | --- | --- | --- |
| **Prism Chat (Windows)** | Organizes research projects, Markdown notes, and source synthesis | Local Ollama or BYOK Cloud | Local desktop storage | Structuring notes & literature |
| **Prism Studio (Windows)** | Full LaTeX paper/presentation editor, BibTeX refs & PDF compile | Local Ollama or BYOK Cloud | Local `.tex` / `.bib` files | Writing & compiling PDFs |
| **Browser Demo** | Zero-install preview of Chat + Studio UI | Simulated / optional local Ollama | Browser `localStorage` | Trying the workflow in 10s |

---

## Quickstart

1. Read **[Your first Prism AI session](docs/first-session.md)**.
2. Download the Windows applications from the **[latest release](https://github.com/clearcut-labs/Prism-Ai/releases/latest)**.
3. Create a focused project in **Prism Chat** and organize your Markdown notes.
4. Open **Prism Studio** to draft a LaTeX paper or presentation and compile to PDF.
5. Review AI-proposed edits and verify important claims and citations against primary sources.

> **Note:** Prism AI does not guarantee that AI-generated answers, retrieved material, or citations are accurate. Always verify important claims and references yourself.

---

## Architecture

<details open>
  <summary><strong>How Prism Chat, Prism Studio, and Local/BYOK AI connect (Mermaid diagram)</strong></summary>

```mermaid
flowchart LR
  Notes["Markdown & Research Notes"] --> Chat["Prism Chat (Windows)"]
  Chat -->|"Local inference"| Ollama["Local Ollama Server"]
  Chat -->|"Optional BYOK"| Cloud["User-Configured Cloud API"]
  Ollama --> Draft["Structured Outline & Drafts"]
  Cloud --> Draft
  Draft --> Studio["Prism Studio (LaTeX + BibTeX)"]
  Studio -->|"Tectonic / LaTeX"| PDF["Compiled PDF & Slides"]
```

</details>

<details>
  <summary><strong>Windows Installation & Troubleshooting</strong></summary>

  - Follow the step-by-step [Windows installation & troubleshooting guide](docs/installation.md).
  - Target platform: **Windows** (latest documented release: `v3.2.0`).
  - Early-stage software: features and behavior may change between releases.

</details>

<details>
  <summary><strong>Configuration: Local Ollama & Bring-Your-Own-Key (BYOK)</strong></summary>

  - **Local AI:** See [Ollama and local models](docs/local-models.md) for local model setup. Note that local inference does not mean every feature works offline.
  - **Cloud BYOK:** Cloud requests send included prompt context directly to the provider you configure. Never submit sensitive material unless you understand that provider's data handling.

</details>

<details>
  <summary><strong>Browser Workspace Limitations & Privacy Notes</strong></summary>

  - The interactive browser demo does **not** include live web search, source retrieval, citation verification, or built-in cloud AI providers.
  - The Chat + Studio preview uses simulated sign-in and browser-local data (`localStorage`), with mock AI/database/PDF behaviors by default.
  - Optional provider calls from the browser preview send prompts and supplied keys directly from browser JavaScript to the configured endpoint-do not use a key you cannot expose to same-origin browser JS.
  - Read the [browser workspace guide](docs/browser-demo.md) for connection instructions and full limitations.

</details>

---

## Documentation

| Guide | Topic |
| --- | --- |
| [Prism AI Handbook](docs/README.md) | Complete documentation index |
| [First Session Guide](docs/first-session.md) | End-to-end starter walkthrough |
| [Research & Markdown Workflow](docs/research-workflow.md) | Organizing notes and sources |
| [LaTeX Writing Workflow](docs/latex-workflow.md) | Drafting papers, slides, and BibTeX |
| [FAQ](docs/faq.md) · [Roadmap](project/ROADMAP.md) · [Changelog](CHANGELOG.md) | Answers, plans, and release history |
| [Project Structure](docs/PROJECT_STRUCTURE.md) · [Contributing](CONTRIBUTING.md) · [Security](SECURITY.md) | Repo layout and policies |

---

## Project Status, Transparency & Community

- **Repository scope:** This public repository contains the browser workspace, documentation, project records, and repository automation. It does **not** currently contain the complete source code for the packaged Windows applications.
- **License: MIT.** The [MIT License](LICENSE) applies to files in this repository and does not automatically cover omitted components, third-party software, or separately distributed assets.
- **History:** Prism AI began as an educational PyTorch Transformer prototype ([v1.0.0 release notes](docs/releases/v1.0.0.md)); the current product is the Windows research and writing workspace.

**Community & Support:** [Issues](https://github.com/clearcut-labs/Prism-Ai/issues) · [Discussions](https://github.com/clearcut-labs/Prism-Ai/discussions) · [r/PrismAIApp](https://www.reddit.com/r/PrismAIApp/) · [Instagram (@prismhq.ai)](https://www.instagram.com/prismhq.ai/) · [DEV.to](https://dev.to/prismaidev) · [Support Policy](docs/support.md)

<p align="center">
  <sub>Maintained by <a href="https://github.com/clearcut-labs">Clearcut Labs</a> · Built by <a href="https://github.com/akahn30">@akahn30</a></sub>
</p>
