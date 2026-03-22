# ZenithDAO

> Modular on-chain governance framework with Time-Weighted Voting on Stellar

---

## Overview

ZenithDAO is a **modular governance framework** for the Stellar ecosystem. It introduces **Time-Weighted Voting Power**, where a participant's influence on proposals scales with how long they have held their governance tokens — rewarding long-term aligned stakeholders over short-term actors.

All proposals, votes, and treasury executions are handled transparently by Soroban smart contracts, with no off-chain dependencies for core governance logic.

---

## Features

- **Time-Weighted Voting** — Voting power scales with token holding duration
- **Proposal Management** — On-chain lifecycle from submission to execution
- **Treasury Execution** — Trustless, contract-driven fund management
- **Modular Architecture** — Governance modules can be extended or replaced
- **Fully Transparent** — All actions recorded immutably on Stellar via Soroban

---

## Getting Started

### Prerequisites

- [Rust](https://www.rust-lang.org/tools/install)
- [Soroban CLI](https://soroban.stellar.org/docs/getting-started/setup)
- [Node.js](https://nodejs.org/) (for the voting UI)

### Installation

**1. Deploy the DAO governance contracts:**
```bash
make deploy-dao
```

**2. Launch the voting interface:**
```bash
cd web && npm dev
```

---

## Project Structure

```
zenithdao/
├── contracts/          # Soroban governance smart contracts
├── web/                # Voting and proposal management UI
├── modules/            # Pluggable governance modules
├── Makefile            # Deploy commands
└── CONTRIBUTING.md     # Contribution guidelines
```

---

## How It Works

1. Token holders accumulate **Time-Weighted Voting Power** the longer they hold without selling
2. Any eligible member can submit a **governance proposal** on-chain
3. Members vote during the designated voting window
4. Approved proposals are **executed by the Soroban contract** — including treasury transfers — without manual intervention

---

## Contributing

ZenithDAO welcomes contributions of new governance modules and improvements to existing ones. Follow the guidelines in [CONTRIBUTING.md](./CONTRIBUTING.md) for submitting governance modules and other enhancements.

---

## License

This project is licensed under the [GPL-3.0 License](./LICENSE).
