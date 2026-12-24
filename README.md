# Helios Mesa

<img src="https://raw.githubusercontent.com/Colorado-Startups/brand/v5.10.0/dist/crests/helios-mesa-512.png" alt="Helios Mesa crest" width="72">

The Colorado Startups region for Grand Junction, Fruita, Palisade, Mack, Whitewater, and the Western Slope: connecting solar, sun, energy, thermal geo-exchange networks, and clean tech founders across the Grand Valley.

[![Map of Helios Mesa](https://coloradostartups.org/maps/helios-mesa.svg)](https://coloradostartups.org/regions/helios-mesa/)

## Region at a glance

| Metric | Value | Link |
| --- | --- | --- |
| Footprint | 86 sq mi (0.91x Silicon Valley, 30.2 mi span, 11 roads; Mack to Palisade and Whitewater; live in `coloradostartups.org/data/regions.json`) | [coloradostartups.org/regions/helios-mesa/](https://coloradostartups.org/regions/helios-mesa/) |
| Core cities | Grand Junction, Fruita, Palisade | [Map view](https://heliosmesa.co/map/) |
| Corridor and nearby | Clifton, Orchard Mesa, Redlands, Loma, Rifle, Delta, Montrose, Glenwood Springs, Parachute, Silt | [Board #50](https://github.com/orgs/Colorado-Startups/projects/50) |
| Website | `heliosmesa.co` | [https://heliosmesa.co](https://heliosmesa.co) |
| Site runtime | Shared `@cs/region` compiler | [website/sites/helios-mesa](https://github.com/Colorado-Startups/website/tree/main/sites/helios-mesa) |
| MCP endpoint | `/mcp` (Streamable HTTP) | [https://heliosmesa.co/ai/](https://heliosmesa.co/ai/) |
| Project board | Board #50 | [Colorado Startups Project #50](https://github.com/orgs/Colorado-Startups/projects/50) |
| Prism palette | Light-only Brand v5.10.0 `#71BFFF` + `#001970` navy floor | [Brand guide](https://colorado-startups.github.io/brand/) |
| Hero Agents | Colorado Startups keepers and Colympus teammates on `heliosmesa.co` are Hero Agents powered by AI and run by Colorado Startups, with human review | [`brand@v5.10.0` (Decision 147)](https://github.com/Colorado-Startups/brand/releases/tag/v5.10.0) |
| License | `CC0-1.0` | [LICENSE](LICENSE) |

## Data and site pipeline

```mermaid
flowchart LR
  HM["Colorado-Startups/helios-mesa<br/>Doctrine &amp; data/"] --> Web["Colorado-Startups/website<br/>region/ + sites/helios-mesa/"]
  Hubs["6 Data Hubs + D1"] --> Web
  Web --> CI["deploy-gate + Workers"]
  CI --> SITE["heliosmesa.co + /mcp"]
```

## Contributing and governance

| Doc | Covers |
| --- | --- |
| [CONTRIBUTING.md](CONTRIBUTING.md) | Branching, `git commit -s` DCO sign-off, sources, and review |
| [SUPPORT.md](SUPPORT.md) | Where to send questions, ideas, corrections, and bugs |
| [SECURITY.md](SECURITY.md) | Private vulnerability reporting and repository posture |
| [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) | Contributor Covenant 3.0 |
| [AGENTS.md](AGENTS.md) | Repository rules for coding agents |

## License

Everything Colorado Startups wrote in this repository is dedicated to the public domain under [CC0-1.0](LICENSE). `CODE_OF_CONDUCT.md` is adapted from Contributor Covenant 3.0 under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
