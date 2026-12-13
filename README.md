# swap.online exchange source reference

This repository preserves the **swap.online** multi-currency wallet and exchange source as a technical reference. The original project is credited to [swap.online](https://github.com/swaponline/MultiCurrencyWallet), and its [MIT license](LICENSE) names swap.online as the copyright holder.

## What the code contains

The source combines a browser wallet and exchange interface with swap protocol modules, bot services, chain integrations, configuration, and build tooling. The upstream [core documentation](docs/CORE.md) describes `src/core` as an in-browser atomic-swap protocol based on hashed time-locked contracts (HTLCs). Other documentation covers [atomic swaps](docs/ATOMIC_SWAPS.md), [turbo swaps](docs/TURBO_SWAPS.md), [clients](docs/CLIENTS.md), and [fees](docs/FEES.md).

A high-level flow through the source is:

1. Front-end code under `src/front` presents the wallet/exchange interface and reads environment-specific configuration.
2. Swap logic under `src/core` coordinates swap flows, orders, authentication, and room messages.
3. Shared and common modules provide types and utilities used by multiple parts of the codebase.
4. Bot code under `src/bot` handles automated order and price workflows. `src/back/nextcoin` contains a separate NEXT.coin service integration.

The modules and their relationships are documented in the source and upstream guides.

```mermaid
flowchart LR
    Browser["Browser wallet and exchange UI<br/>src/front"]
    Core["Swap flows and orders<br/>src/core"]
    Shared["Shared modules<br/>src/common"]
    Bot["Automated order workflows<br/>src/bot"]
    Config["Environment configuration<br/>src/front/config"]
    Browser --> Core
    Browser --> Config
    Core --> Shared
    Bot --> Core
```

## Source map

| Path | Role |
| --- | --- |
| [`src/front`](src/front) | Browser interface, client code, configuration, and front-end tools |
| [`src/core`](src/core) | Swap protocol, flows, orders, authentication, and related tests |
| [`src/common`](src/common) | Shared cross-package code and type checks |
| [`src/bot`](src/bot) | Automated trading and order-handling source |
| [`src/back/nextcoin`](src/back/nextcoin) | NEXT.coin back-end integration and scripts |
| [`webpack`](webpack) | Development and production bundler configuration |
| [`tests`](tests) | Unit and end-to-end test source |
| [`docs`](docs) | Original technical, installation, and configuration documentation |

## Local setup and commands

The upstream [installation guide](docs/INSTALLATION.md) specifies **Node.js 14**, `npm i`, and `npm run dev` for a testnet development server at `http://localhost:9001`. It also documents `npm run dev:mainnet` and a mainnet build. This legacy dependency set is intended for the Node.js version in that guide.

```bash
npm install
npm run dev
```

The `package.json` scripts also expose `npm test`, `npm run core:test`, `npm run common:test`, and `npm run test:e2e`. The end-to-end tests and swap flows use external services and network configuration. The checked-in example configuration files and [configuration guide](docs/CONFIGURATION.md) document their settings.

## Source and attribution

The [`docs`](docs) directory preserves the upstream protocol, installation, and contribution guides. Consult the [upstream project](https://github.com/swaponline/MultiCurrencyWallet) for its development history and original authorship.
