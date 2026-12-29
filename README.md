# Prism AI

<p align="center">
  A Windows-first research and academic writing workspace, built by Clearcut Labs.
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/identity/hero-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/identity/hero-light.svg">
    <img src="assets/identity/hero-dark.svg" width="100%" alt="Prism AI research and writing workspace">
  </picture>
</p>

<p align="center">
  <img src="prism-banner.jpg" width="100%" alt="Prism AI banner">
</p>

<p align="center">
  <a href="https://github.com/Clearcut-Labs/Prism-Ai/releases/latest"><img src="https://img.shields.io/github/v/release/Clearcut-Labs/Prism-Ai?display_name=tag&style=flat-square&color=7c3aed" alt="Latest GitHub release"></a>
  <a href="https://clearcut-labs.github.io/Prism-Ai/browser-demo.html"><img src="https://img.shields.io/badge/Demo-Browser_Workspace-0284c7?style=flat-square" alt="Browser demo"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-10b981?style=flat-square" alt="MIT license"></a>
  <a href="docs/README.md"><img src="https://img.shields.io/badge/Docs-Handbook-db2777?style=flat-square" alt="Documentation handbook"></a>
</p>

<p align="center">
  <a href="#see-prism-in-action">See Prism</a> ·
  <a href="#install-prism-ai-for-windows">Install</a> ·
  <a href="#modes--capabilities">Capabilities</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#documentation">Documentation</a> ·
  <a href="#project-status-transparency--community">Community</a>
</p>

---

## What is Prism AI?

**One workspace, two connected modes.** Use **Prism Chat** to organize projects, conversations, source notes, and Markdown drafts. Move into **Prism Studio** to write LaTeX papers and presentations, manage BibTeX references, review proposed AI edits, and compile PDFs.

Choose local inference through Ollama or configure a supported cloud provider with your own API key. You choose the AI provider and stay in control of the work.

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>Prism Chat</h3>
      <p>Research projects, conversations, source notes, continuity, and Markdown drafts.</p>
      <a href="https://clearcut-labs.github.io/Prism-Ai/workspace.html?mode=chat">Explore Chat preview</a>
    </td>
    <td width="50%" valign="top">
      <h3>Prism Studio</h3>
      <p>LaTeX papers, presentations, BibTeX references, reviewed edits, and PDF output.</p>
      <a href="https://clearcut-labs.github.io/Prism-Ai/workspace.html?mode=studio">Explore Studio preview</a>
    </td>
  </tr>
</table>

## Contents

- [See Prism in action](#see-prism-in-action)
- [Install Prism AI for Windows](#install-prism-ai-for-windows)
- [Modes & capabilities](#modes--capabilities)
- [Quickstart](#quickstart)
- [Architecture](#architecture)
- [Documentation](#documentation)
- [Project status, transparency & community](#project-status-transparency--community)

## See Prism in action

<p align="center">
  <code>prism chat --project literature-review</code><br>
  <code>prism studio open paper.tex + references.bib</code><br>
  <code>tectonic compile paper.tex</code>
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

<p align="center"><em>These are sample-mode browser previews, not screenshots of the packaged Windows applications. Click either preview to explore that browser workflow.</em></p>

<p align="center">
  <a href="https://clearcut-labs.github.io/Prism-Ai/"><strong>Open the Prism browser experience</strong></a> ·
  <a href="https://github.com/Clearcut-Labs/Prism-Ai/releases/latest"><strong>Get the Windows release</strong></a>
</p>

---

## The Prism workflow

<p align="center">
  <img src="assets/identity/workflow.svg" width="100%" alt="Animated Prism workflow: sources flow into Prism Chat, continue into Prism Studio, and become finished documents">
</p>

<p align="center"><sub>Keep your sources close. Keep the final say. Move from collected knowledge to reviewed, typeset work.</sub></p>

## Install Prism AI for Windows

<blockquote>
  <strong>Current installer:</strong> Prism AI 3.2.0 security update.<br>
  <strong>Release:</strong> <a href="https://github.com/Clearcut-Labs/Prism-Ai/releases/tag/v3.2.0-windows-setup-2">v3.2.0-windows-setup-2</a><br>
  <strong>SHA-256:</strong> `ac926c6c4349af37ceca3d3e76f14839cd14bfd6e1b36ae77a7f1a1fdc2ef94e`<br>
  <strong>Download:</strong> <a href="https://github.com/Clearcut-Labs/Prism-Ai/releases/download/v3.2.0-windows-setup-2/Prism-3.2.0-Setup.exe">Prism-3.2.0-Setup.exe</a>
</blockquote>

### Optional pinned PowerShell installer helper

The helper below is pinned to an immutable repository commit. Download it, inspect its contents, and only then run it:

```powershell
$script = Join-Path $PWD "prism-install.ps1"
Invoke-WebRequest -Uri "https://raw.githubusercontent.com/Clearcut-Labs/Prism-Ai/e722fe8d329b9c5b131faaf113e37d1f03cad548/scripts/install.ps1" -OutFile $script
Get-Content $script
# Run only after reviewing the downloaded script.
& $script
```

The helper verifies the installer SHA-256 before launching it. The commit pin should be updated only after reviewing a change to `scripts/install.ps1`.

1. Download `Prism-3.2.0-Setup.exe` from the [security update release](https://github.com/Clearcut-Labs/Prism-Ai/releases/tag/v3.2.0-windows-setup-2).
2. Open PowerShell in the folder where you downloaded the installer.
3. Verify the file before running it:

```powershell
$expected = 'ac926c6c4349af37ceca3d3e76f14839cd14bfd6e1b36ae77a7f1a1fdc2ef94e'
$actual = (Get-FileHash -LiteralPath '.\Prism-3.2.0-Setup.exe' -Algorithm SHA256).Hash.ToLowerInvariant()

if ($actual -ne $expected) {
    throw 'Checksum mismatch. Do not run this installer. Download a fresh copy.'
}

'Checksum matches the published release digest.'
```

4. Run the installer only if the checksum matches.

You can also compare the file against [SHA256SUMS](SHA256SUMS). The repository's PowerShell helper is available at [scripts/install.ps1](scripts/install.ps1); inspect it before use.

> **Release qualification:** The current security-update release describes itself as a development-channel build. It is not code-signed, and native Windows qualification is not complete. Read the release notes before relying on it.

---

## Modes & capabilities

| Mode / Surface | What it does | AI backend | Persistence | Best for |
| --- | --- | --- | --- | --- |
| **Prism Chat (Windows)** | Organizes research projects, Markdown notes, and source synthesis | Local Ollama or BYOK Cloud | Local desktop storage | Structuring notes and literature |
| **Prism Studio (Windows)** | LaTeX paper/presentation editor, BibTeX references, and PDF compilation | Local Ollama or BYOK Cloud | Local `.tex` / `.bib` files | Writing and compiling PDFs |
| **Browser Demo** | Zero-install preview of Chat + Studio UI | Simulated / optional local Ollama | Browser `localStorage` | Trying the workflow quickly |

## Quickstart

1. Read **[Your first Prism AI session](docs/first-session.md)**.
2. Download the Windows applications from the **[security update release](https://github.com/Clearcut-Labs/Prism-Ai/releases/tag/v3.2.0-windows-setup-2)**.
3. Create a focused project in **Prism Chat** and organize your Markdown notes.
4. Open **Prism Studio** to draft a LaTeX paper or presentation and compile to PDF.
5. Review AI-proposed edits and verify important claims and citations against primary sources.

> Prism AI does not guarantee that AI-generated answers, retrieved material, or citations are accurate. Always verify important claims and references yourself.

---

## Architecture

<details open>
  <summary><strong>How Prism Chat, Prism Studio, and Local/BYOK AI connect</strong></summary>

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
  - Target platform: **Windows** (latest documented product version: `v3.2.0`).
  - Early-stage software: features and behavior may change between releases.

</details>

<details>
  <summary><strong>Configuration: Local Ollama & Bring-Your-Own-Key (BYOK)</strong></summary>

  - **Local AI:** See [Ollama and local models](docs/local-models.md) for local model setup. Local inference does not mean every feature works offline.
  - **Cloud BYOK:** Cloud requests send included prompt context directly to the provider you configure. Never submit sensitive material unless you understand that provider's data handling.

</details>

<details>
  <summary><strong>Browser Workspace Limitations & Privacy Notes</strong></summary>

  - The interactive browser demo does **not** include live web search, source retrieval, citation verification, or built-in cloud AI providers.
  - The Chat + Studio preview uses simulated sign-in and browser-local data (`localStorage`), with mock AI/database/PDF behaviors by default.
  - Optional provider calls from the browser preview send prompts and supplied keys directly from browser JavaScript to the configured endpoint. Do not use a key you cannot expose to same-origin browser JavaScript.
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
| [Project Structure](docs/PROJECT_STRUCTURE.md) · [Contributing](CONTRIBUTING.md) · [Security](SECURITY.md) | Repository layout and policies |

---

## Project Status, Transparency & Community

- **Repository scope:** This public repository contains the browser workspace, documentation, project records, and repository automation. It does **not** currently contain the complete source code for the packaged Windows applications.
- **License: MIT.** The [MIT License](LICENSE) applies to files in this repository and does not automatically cover omitted components, third-party software, or separately distributed assets.
- **History:** Prism AI began as an educational PyTorch Transformer prototype ([v1.0.0 release notes](docs/releases/v1.0.0.md)); the current product is the Windows research and writing workspace.

**Community & Support:** [Issues](https://github.com/Clearcut-Labs/Prism-Ai/issues) · [Discussions](https://github.com/Clearcut-Labs/Prism-Ai/discussions) · [r/PrismAIApp](https://www.reddit.com/r/PrismAIApp/) · [Instagram (@prismhq.ai)](https://www.instagram.com/prismhq.ai/) · [DEV.to](https://dev.to/prismaidev) · [Support Policy](docs/support.md)

<p align="center">
  <sub>Maintained by <a href="https://github.com/Clearcut-Labs">Clearcut Labs</a> · Built by <a href="https://github.com/akahn30">@akahn30</a></sub>
</p>
