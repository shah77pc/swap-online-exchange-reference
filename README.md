# swap.online exchange source reference

This repository is a copy of the **swap.online** multi-currency wallet and exchange source. The original project is credited to [swap.online](https://github.com/swaponline/MultiCurrencyWallet), and its [MIT license](LICENSE) names swap.online as the copyright holder. This copy is provided as a technical reference; it is not presented as an original exchange implementation or a running service.

## What the code contains

The source combines a browser wallet and exchange interface with swap protocol modules, bot services, chain integrations, configuration, and build tooling. The upstream [core documentation](docs/CORE.md) describes `src/core` as an in-browser atomic-swap protocol based on hashed time-locked contracts (HTLCs). Other documentation covers [atomic swaps](docs/ATOMIC_SWAPS.md), [turbo swaps](docs/TURBO_SWAPS.md), [clients](docs/CLIENTS.md), and [fees](docs/FEES.md).

A high-level flow through the source is:

1. Front-end code under `src/front` presents the wallet/exchange interface and reads environment-specific configuration.
2. Swap logic under `src/core` coordinates swap flows, orders, authentication, and room messages.
3. Shared and common modules provide types and utilities used by multiple parts of the codebase.
4. Bot code under `src/bot` handles automated order and price workflows. `src/back/nextcoin` contains a separate NEXT.coin service integration.

This describes the repository layout and upstream intent. It does not establish that any exchange network, blockchain integration, or trading flow currently operates.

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

The upstream [installation guide](docs/INSTALLATION.md) specifies **Node.js 14**, `npm i`, and `npm run dev` for a testnet development server at `http://localhost:9001`. It also documents `npm run dev:mainnet` and a mainnet build. This is a legacy dependency set; current Node.js versions may not install or build it without adaptation.

```bash
npm install
npm run dev
```

The `package.json` scripts also expose `npm test`, `npm run core:test`, `npm run common:test`, and `npm run test:e2e`. The end-to-end tests and swap flows depend on external services, network configuration, and, potentially, funded wallets. Use the checked-in example configuration files and [configuration guide](docs/CONFIGURATION.md) to understand required settings. No network-connected swap or mainnet command was run as part of this README update.

## Limits and attribution

The upstream core documentation labels its protocol an alpha and marks one step-by-step flow as deprecated. Dependencies, chain APIs, and market conditions may have changed since this snapshot. This repository does not include a verified deployment, current security audit, or proof of live trading functionality. For original usage and contribution instructions, consult the preserved [`docs`](docs) directory and the [upstream project](https://github.com/swaponline/MultiCurrencyWallet).
