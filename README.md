<div align="center">

# Nitorel Browser

### Browse. Capture. Connect.

**An experimental, open-source, Chromium-based browser for personal knowledge management.**

Built from [Ardia](https://github.com/ardia-browser/ardia). Developed for Linux and Wayland first.

[Website](https://nitorel.com) · [Project status](#development-status) · [Roadmap](#roadmap) · [Contributing](#contributing)

</div>

---

> [!WARNING]
> **Under active development — not ready for everyday use.** No verified public Nitorel Browser release is available yet. The current priority is an isolated Linux Technical Preview; PKM integrations remain disabled until their security acceptance is complete.

## Why Nitorel Browser?

A browser is where much of our research, reading, and work takes place, but the knowledge we collect often ends up scattered across tabs, bookmarks, notes, and other apps.

Nitorel Browser explores a different direction: **make the browser a natural part of a personal knowledge system**, while preserving the familiar web and keeping users in control of what gets captured or shared.

The project started as an [Ardia](https://github.com/ardia-browser/ardia) fork, motivated by its tab, folder, and workspace experience and by the desire to improve stability on Linux/Wayland. We are **not building a new web engine**: the browser uses the Chromium-based Ardia foundation.

## Current focus: Linux Technical Preview

The first milestone is deliberately narrow:

- Compile and verify an exact Chromium/Ardia engine build.
- Package the Linux development browser.
- Test it in a real Hyprland/Wayland session: tabs, folders, workspaces, session recovery, video, renderer behavior, sandboxing, and a sustained stability run.
- Keep an **isolated Nitorel Browser profile**; do not alter existing Ardia or Chromium profiles.
- Ship a PKM-disabled Technical Preview only after its engine and physical stability gates pass.

**Important:** Build scripts and upstream features in this repository do not imply that a Nitorel-specific Linux binary, installer, or release has passed acceptance.

## Roadmap

| Area | Intent | Status |
| --- | --- | --- |
| Browser foundation | Forked Ardia / Chromium engine and native browser shell | In development |
| Linux Technical Preview | Verified engine, Linux package, physical Hyprland acceptance | Pending acceptance |
| Nitorel Bridge | Permission-controlled integration contracts and isolated mock tests | Prototype |
| Dump | Capture selected text, ideas, and web source metadata | Planned integration |
| Marks | Save and organize research, excerpts, and citations | Planned integration |
| Research Layer | Evaluate techniques from [Deta Surf](https://github.com/deta/surf) for source-linked notes and web extraction | Research only |
| Local AI | Optional user-initiated model integration, including Ollama | Proposal |
| Day, Habit, Contour, Hermes | Broader Nitorel ecosystem integration | Future; not included in Technical Preview |

**No live PKM access is enabled in the Technical Preview.** OAuth, MCP resource binding, account isolation, local secret storage, and the renderer trust boundary must pass separate acceptance before any integration is enabled.

## Research Layer: learning from Deta Surf

We are evaluating **selected techniques**, not incorporating Surf as a second browser or replacing our native shell.

Potential building blocks:

- Cleaned article capture with URL, title, selected text, and provenance.
- Source-linked citations pointing back to a webpage, PDF page, or video timestamp.
- Research notebooks mapped to Nitorel Marks without duplicating canonical user data.
- Optional local AI use only with explicit user action and selected context.

No Surf-derived feature is being advertised as implemented. See the [Deta Surf repository](https://github.com/deta/surf) for the upstream project.

## Technology and architecture

- **Engine:** Chromium, using Ardia's engine patches and Chromium integration.
- **Native UI:** Rust with GPUI/Aura-related browser integration.
- **Target platform:** Linux x86-64, with Omarchy / Hyprland / Wayland as the initial validation environment.
- **Integration direction:** Nitorel MCP + OAuth, through permission-controlled interfaces; no arbitrary web page gets privileged native API access.

### Repository layout

This fork retains the upstream layout while Nitorel-specific work is developed separately:

```text
crates/            Native Rust browser and UI layers
engine/            Chromium integration and patch series
scripts/linux/     Linux build, packaging, and acceptance tooling
packages/          Shared packages and engine-related code
apps/              Upstream applications and website assets
spec/              Engineering specifications
```

> Some directories, images, scripts and workflows are still inherited from Ardia and may refer to upstream platforms, releases, and branding. They are **not** Nitorel releases or installation instructions.

## Building and testing

This is currently a development repository. **There is no verified one-command public installation path for Nitorel Browser yet.** Chromium engine builds are resource-intensive and must match the source checkout and engine key.

Review `scripts/linux/`, `spec/engine/build.md`, and the repository's test documentation before attempting a build. Do not use Ardia's published packages as if they were Nitorel Browser binaries.

We will publish reproducible Nitorel-specific build, verification, installation, and removal instructions after the Technical Preview gates pass.

## Contributing

We especially welcome feedback and technical expertise in:

- Chromium and native browser architecture.
- Rust / GPUI / Linux packaging.
- Wayland, Hyprland, renderer stability and sandboxing.
- Secure OAuth/MCP integrations and least-privilege resource access.
- Web extraction, accessibility, provenance and research workflows.
- Privacy-respecting, user-controlled local AI.

Open an [issue](https://github.com/chaoticbrainst-stack/nitorel-browser/issues) to describe a bug, design idea, compatibility concern, or an area where you can help. Please explain your environment and reproducible steps for technical reports.

**Contributions should be scoped to the current acceptance gates** rather than adding unrelated features before the initial Linux preview.

## Upstream and attribution

Nitorel Browser is a **fork of [Ardia](https://github.com/ardia-browser/ardia)**, not an official Ardia release or endorsement. We acknowledge Ardia's developers and the open-source projects on which it depends.

- Original Ardia project: https://github.com/ardia-browser/ardia
- Chromium: https://www.chromium.org/
- Deta Surf (research reference only): https://github.com/deta/surf
- Nitorel ecosystem: https://nitorel.com

### License

This fork retains upstream licensing and notices. The combined Ardia-derived distribution is licensed under **GPL-3.0** because of GPL-licensed engine patches; upstream Ardia-authored source components may have **Apache-2.0** licensing. Chromium and other dependencies retain their respective licenses. Consult [LICENSE](LICENSE), [LICENSE.Apache-2.0](LICENSE.Apache-2.0), and [NOTICE](NOTICE), including any file-level notices, before redistributing binaries.

Names, logos, and other third-party trademarks are not relicensed by these source-code licenses.

---

**Nitorel Browser is an experiment in making research and knowledge capture feel native to browsing.** Our first task is to make it run reliably on Linux.
