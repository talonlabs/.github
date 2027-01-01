<div align="center">

<img src="https://raw.githubusercontent.com/talonlabs/.github/main/assets/talonlabs-logo.png" width="72" height="72" alt="Talon Labs" />

<h1>Talon Labs</h1>

<p><b>Deterministic QA &amp; Verification Infrastructure for Software and AI Agents.</b></p>

<p>
  <img alt="TypeScript" src="https://img.shields.io/badge/language-TypeScript-57606a?style=flat-square&amp;labelColor=24292f">
  <img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-57606a?style=flat-square&amp;labelColor=24292f">
  <img alt="Node.js &gt;= 20" src="https://img.shields.io/badge/Node.js-%3E%3D%2020-57606a?style=flat-square&amp;labelColor=24292f">
</p>

</div>

Open-source deterministic QA tools, boundary test data, and safe agent verification — zero-flake, fail-closed, proof over claims. Every project documents what has been verified, under which conditions, and with reproducible artifacts.

## Projects

| Project | What it does | Install / Try |
| --- | --- | --- |
| [**RIFT**](https://github.com/talonlabs/rift) | Turns AI-explored test paths into human-confirmed, gate-verified E2E plans. Regression runs with zero LLM calls. | `npx --yes @talonlabs/rift@0.2.2 demo /tmp/rift-demo` |
| [**bvakit**](https://github.com/talonlabs/bvakit) | Deterministic boundary-value &amp; synthetic test-data factory covering 13 China domestic and global QA domains, with CLI, offline Web PWA, and Chrome/Edge extension. | `npx --yes bvakit@0.2.0 idcard --seed 42 --format json` · [Live Web PWA](https://talonlabs.github.io/bvakit/) |
| [**TraceProof**](https://github.com/talonlabs/traceproof) | Deterministic 4-layer QA SOP and CI verification framework for AI agents and MCP servers: offline replay with `llmCalls: 0`, contract probes, injection and chaos checks, and Fail-Closed Proof Receipts. | `npx --yes @talonlabs/traceproof@0.4.0 --help` |
| [**Voice-to-Browser Middleware**](https://github.com/talonlabs/vtb-middleware) | Turns streaming English and Chinese voice commands into confidence-gated actions for Playwright, CDP, and Agent Browser. | `npm install @talonlabs/sdk@0.3.1` |

## Packages on npm

- **RIFT:** [`@talonlabs/rift@0.2.2`](https://www.npmjs.com/package/@talonlabs/rift)
- **bvakit:** [`@talonlabs/bvakit@0.2.0`](https://www.npmjs.com/package/@talonlabs/bvakit), [`@talonlabs/bvakit-core@0.2.0`](https://www.npmjs.com/package/@talonlabs/bvakit-core), and [`bvakit@0.2.0`](https://www.npmjs.com/package/bvakit)
- **TraceProof:** [`@talonlabs/traceproof@0.4.0`](https://www.npmjs.com/package/@talonlabs/traceproof)
- **Voice-to-Browser Middleware:** [`@talonlabs/sdk@0.3.1`](https://www.npmjs.com/package/@talonlabs/sdk) and its ten companion `@talonlabs/*` packages

## Brand &amp; Trademark Notice

All source code and documentation in public Talon Labs repositories are licensed under the MIT License unless otherwise noted. The **Talon Labs** name, logos, and brand visual assets are reserved and may not be used to imply official endorsement or for unauthorized commercial promotion.

## Contact

Talon Labs Contributors: [maintainers@talonlabs.dev](mailto:maintainers@talonlabs.dev)

---

## Part of Talon Labs

Deterministic QA & Verification Infrastructure for Software and AI Agents.

[RIFT](https://github.com/talonlabs/rift) | [VTB](https://github.com/talonlabs/vtb-middleware) | [bvakit](https://github.com/talonlabs/bvakit) | [TraceProof](https://github.com/talonlabs/traceproof)

[All Talon Labs projects](https://github.com/talonlabs) | [X](https://x.com/TalonLabsx) | [Juejin](https://juejin.cn/user/3198905484062489)
