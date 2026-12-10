<div align="center">

<a href="https://zakath.online"><img src="assets/banner.png" alt="Zakath Online: open-source Zakat, done transparently" width="100%"></a>

<p><strong>Open-source tools for calculating and understanding Zakat, built in the open and reviewed in the open.</strong></p>

<p>
  <a href="https://zakath.online"><strong>zakath.online</strong></a> ·
  <a href="https://docs.zakath.online">Docs</a> ·
  <a href="https://github.com/Zakath-Online/Zakath-Docs/blob/main/roadmap.md">Roadmap</a> ·
  <a href="https://github.com/Zakath-Online/.github/discussions">Discussions</a> ·
  <a href="https://github.com/Zakath-Online/.github/blob/main/CONTRIBUTING.md">Contribute</a> ·
  <a href="https://github.com/Zakath-Online/.github/blob/main/CODE_OF_CONDUCT.md">Code of Conduct</a> ·
  <a href="https://github.com/Zakath-Online/.github/blob/main/SECURITY.md">Security</a>
</p>

</div>

---

## Why Zakath Online

Zakat is a pillar of Islam, yet many people calculate it with spreadsheets, rough rules of thumb or tools that hide their assumptions. **Zakath Online** is building something different: tools that show their working.

- **Transparent.** Every result explains which assets were counted, what was deducted, which nisab applied and why.
- **Methodology-driven.** The software holds no hidden rulings. Every ruling-dependent parameter lives in a documented, versioned methodology that anyone can read.
- **Honest.** We do not issue fatwas, invent references or claim endorsements we do not have. Until a methodology completes scholarly review, results are clearly marked as *not authoritative*.
- **Private.** Calculations run on your device. No accounts, no trackers, and no selling of data.
- **Open.** Code is Apache-2.0 and documentation is CC BY 4.0, so anyone can audit, reuse and improve it.

## Repositories

| Repository | What it is | Stack | Status |
| --- | --- | --- | --- |
| [**Zakath-Web**](https://github.com/Zakath-Online/Zakath-Web) | Website and calculator at [zakath.online](https://zakath.online) | Next.js 16, React 19, Tailwind CSS 4, Cloudflare Workers | 🟢 Live preview (v0.1.0) |
| [**Zakath-Engine**](https://github.com/Zakath-Online/Zakath-Engine) | Deterministic, methodology-driven calculation engine | TypeScript, decimal.js | 🟡 Preview (v0.1.0) |
| [**Zakath-Methodologies**](https://github.com/Zakath-Online/Zakath-Methodologies) | Documented methodologies and the scholarly review process | Markdown | 🟠 Drafting |
| [**Zakath-Integrations**](https://github.com/Zakath-Online/Zakath-Integrations) | Gold, silver and currency price adapters | TypeScript | 🟡 Preview (v0.1.0, mocks only) |
| [**Zakath-Docs**](https://github.com/Zakath-Online/Zakath-Docs) | Contributor handbook and technical docs at [docs.zakath.online](https://docs.zakath.online) | Markdown, Jekyll, GitHub Pages | 🟢 Live (content drafting) |
| [**.github**](https://github.com/Zakath-Online/.github) | Organisation policies, templates and this profile | Markdown | 🟢 Active |

## How it fits together

```mermaid
flowchart LR
  M[Zakath-Methodologies<br/>reviewed rulings as data] --> E[Zakath-Engine<br/>deterministic calculation]
  I[Zakath-Integrations<br/>prices and exchange rates] --> E
  E --> W[Zakath-Web<br/>zakath.online]
  D[Zakath-Docs<br/>docs.zakath.online] -.-> W
```

## Get involved

We welcome developers, designers, translators, accessibility testers, writers and people with Islamic scholarship.

1. Read the [contributing guide](https://github.com/Zakath-Online/.github/blob/main/CONTRIBUTING.md) and the [Code of Conduct](https://github.com/Zakath-Online/.github/blob/main/CODE_OF_CONDUCT.md).
2. Pick an issue labelled [`good first issue`](https://github.com/search?q=org%3AZakath-Online+label%3A%22good+first+issue%22+state%3Aopen&type=issues) or [`help wanted`](https://github.com/search?q=org%3AZakath-Online+label%3A%22help+wanted%22+state%3Aopen&type=issues).
3. Say hello or ask a question in [Discussions](https://github.com/Zakath-Online/.github/discussions).
4. To discuss what *should* be calculated, open a methodology proposal in [Zakath-Methodologies](https://github.com/Zakath-Online/Zakath-Methodologies).

## Contact

| | |
| --- | --- |
| General | [hello@zakath.online](mailto:hello@zakath.online) |
| Security | [security@zakath.online](mailto:security@zakath.online) (or private reporting on GitHub) |
| Code of Conduct | [conduct@zakath.online](mailto:conduct@zakath.online) |

## Project status

Zakath Online is in **early development**. The engine and web calculator work end to end with a synthetic test methodology. No real methodology has been approved yet. The preview is live at [zakath.online](https://zakath.online) and the docs at [docs.zakath.online](https://docs.zakath.online). See the [roadmap](https://github.com/Zakath-Online/Zakath-Docs/blob/main/roadmap.md) for what comes next.

<div align="center"><sub>Built in the open by Zakath Online contributors · Code under Apache-2.0 · Docs under CC BY 4.0</sub></div>
