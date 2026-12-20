<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/FornaxProject/.github/main/assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/FornaxProject/.github/main/assets/banner-light.svg">
  <img alt="Fornax Project — Self-Hosted AI-Agent Tooling &amp; Kernel-Isolated Automation Bridges" src="https://raw.githubusercontent.com/FornaxProject/.github/main/assets/banner-dark.svg" width="100%">
</picture>

<p>
  <strong>Self-hosted AI-agent tooling built around practical isolation, explicit quotas, and reproducible releases</strong><br/>
  without cloud relays, mandatory Docker daemons, or unverified binaries.
</p>

<p>
  <a href="https://fornaxproject.github.io/agy-tg/">Documentation (EN)</a> ·
  <a href="https://fornaxproject.github.io/agy-tg/ru/">Документация (RU)</a> ·
  <a href="https://github.com/FornaxProject/agy-tg/releases">Releases</a> ·
  <a href="https://a1go.dev">a1go.dev</a>
</p>

</div>

---

### Repositories

| Repository | Role | License |
| :--- | :--- | :---: |
| [**`FornaxProject/agy-tg`**](https://github.com/FornaxProject/agy-tg) | Interactive Telegram bridge for Google Antigravity (`agy acp`) with multi-host SSH backends (`hosts.toml`), Bubblewrap multi-user isolation, 5h/7d quotas, EN/RU i18n, and local `faster-whisper` STT (`~130 MB` idle RAM) | `AGPL-3.0-only` |
| **`Fornax`** *(upcoming)* | Multi-agent Go appliance with embedded Web UI, split-egress proxy, and Git workspace sync | `AGPL-3.0-only` |

### Engineering Principles

- **Kernel-Level Isolation:** Unprivileged system accounts, wildcard-free `sudoers`, and per-user Bubblewrap mount/PID/IPC namespaces.
- **Explicit Quotas & Control:** Hard worker budgets, 5h/7d quota shares, live steering, and interactive approval buttons instead of silent background actions.
- **Zero-Broker Pragmatism:** `systemd --user`, SQLite WAL, and direct/reverse SSH backends — no Redis, Postgres, or mandatory container runtime.
- **Verifiable Supply Chain:** Every release ships with `SHA256SUMS.txt`, keyless Sigstore Cosign `.bundle` signatures, SPDX SBOMs, and GitHub SLSA Build Provenance attestations.

---

**Maintainer:** [@a1exbart](https://github.com/a1exbart) · [a1go.dev](https://a1go.dev)
