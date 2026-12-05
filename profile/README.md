<p align="center">
  <a href="https://becklabs.net">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg" />
      <img alt="Beck Labs: Independent Software R&amp;D Studio" src="./assets/banner-light.svg" width="100%" />
    </picture>
  </a>
</p>

**Beck Labs** is an independent software R&D studio founded and engineered by [Roger Neel](https://x.com/mavenroger). We build native developer products, MIT-licensed open-source instruments, and occasional creative diversions under one roof at **[becklabs.net](https://becklabs.net)** and **[becklabs.dev](https://becklabs.dev)**.

---

### Open Source Instruments (`MIT`)

| ID | Instrument | Status | Description | Install / Link |
| :--- | :--- | :--- | :--- | :--- |
| `OSS-01` | **[Caisson](https://github.com/beckhq/caisson)** | Live ([Releases](https://github.com/beckhq/caisson/releases/latest)) | Native Rust CLI for daemon-shielded sibling APFS developer workspaces, Copy-on-Write git worktree hydration, and O(1) teardown on macOS. | `brew install beckhq/tap/caisson` |
| `OSS-02` | **[Switchgear](https://github.com/beckhq/switchgear)** | Live ([Releases](https://github.com/beckhq/switchgear/releases/latest)) | Single-binary Rust LLM traffic router, dynamic quota-pacing scheduler, prompt-cache protector, and Active/Standby HA fleet console. | `brew install beckhq/tap/switchgear` · [Linux repos](https://pkg.becklabs.dev/index.html) |
| `TAP` | **[homebrew-tap](https://github.com/beckhq/homebrew-tap)** | Live | Official Homebrew tap distributing Beck Labs CLI tools. | `brew tap beckhq/tap` |

```bash
# macOS / Linux via Homebrew
brew install beckhq/tap/caisson
brew install beckhq/tap/switchgear

# Linux native signed repos (pacman / apt / dnf)
curl -fsSL https://pkg.becklabs.dev/setup-repo.sh | sudo sh -s -- switchgear
```

---

### Flagship Products

| ID | Product | Status | Description | Links |
| :--- | :--- | :--- | :--- | :--- |
| `BL-01` | **[Refactor](https://refactorbrowser.com)** | Live | Native Chromium browser built for developers and growth marketers, with Arc-grade tab organization, embedded `adblock-rust`, verifiable privacy, and a built-in inspection workbench. | [refactorbrowser.com](https://refactorbrowser.com) · [Public Feedback](https://github.com/beckhq/refactor-feedback) |

More products, dossiers, and engineering Field Notes live in the studio catalog at **[becklabs.net](https://becklabs.net)**.

---

<sub>
  <strong>Beck Labs</strong> ·
  <a href="https://becklabs.net">becklabs.net</a> ·
  <a href="https://becklabs.dev">becklabs.dev</a> ·
  <a href="https://x.com/mavenroger">@mavenroger</a> ·
  <a href="mailto:roger@becklabs.net">roger@becklabs.net</a>
</sub>
