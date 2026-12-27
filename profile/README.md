<div align="center">

<img src="https://raw.githubusercontent.com/talonlabs/.github/main/assets/talonlabs-logo.png" width="72" height="72" alt="Talon Labs" />

<h1>Talon Labs</h1>

<p><b>Deterministic, evidence-first browser automation and agent infrastructure.</b></p>

<p>
  <img alt="TypeScript" src="https://img.shields.io/badge/language-TypeScript-57606a?style=flat-square&amp;labelColor=24292f">
  <img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-57606a?style=flat-square&amp;labelColor=24292f">
  <img alt="Node.js &gt;= 20" src="https://img.shields.io/badge/Node.js-%3E%3D%2020-57606a?style=flat-square&amp;labelColor=24292f">
</p>

</div>

We build open-source tools that put explicit verification between an agent's decision and a browser action. Our projects document what has been tested, and under which conditions.

## Projects

| Project | What it does | CI |
| --- | --- | --- |
| [**RIFT**](https://github.com/talonlabs/rift) | Turns AI-explored test paths into human-confirmed, gate-verified plans. Regression runs with zero LLM calls. | [![RIFT CI](https://img.shields.io/github/actions/workflow/status/talonlabs/rift/ci.yml?branch=main&style=flat-square&label=CI&labelColor=24292f)](https://github.com/talonlabs/rift/actions/workflows/ci.yml) |
| [**Voice-to-Browser Middleware**](https://github.com/talonlabs/vtb-middleware) | Turns streaming English and Chinese voice commands into confidence-gated actions for Playwright, CDP, and Agent Browser. | [![VTB CI](https://img.shields.io/github/actions/workflow/status/talonlabs/vtb-middleware/ci.yml?branch=main&style=flat-square&label=CI&labelColor=24292f)](https://github.com/talonlabs/vtb-middleware/actions/workflows/ci.yml) |

Both projects are available from source and published on npm.

- **RIFT:** [`@talonlabs/rift@0.1.0`](https://www.npmjs.com/package/@talonlabs/rift); try it with `npx --yes @talonlabs/rift@0.1.0 demo /tmp/rift-demo`.
- **Voice-to-Browser Middleware:** [`@talonlabs/sdk@0.1.1`](https://www.npmjs.com/package/@talonlabs/sdk) and its nine companion packages; install with `npm install @talonlabs/sdk@0.1.1`.

## Contact

Talon Labs Contributors: [maintainers@talonlabs.dev](mailto:maintainers@talonlabs.dev)
