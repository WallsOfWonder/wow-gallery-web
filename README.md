# 🖼️ Walls of Wonder (WoW) - Web Gallery

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](#contributing)

Welcome to the visual heart of **WoW Labs**! This repository houses the user interface for our decentralized, Pay-What-You-Want digital art gallery. We are building a seamless experience where art lovers can discover breathtaking prints and directly support creators using the speed of the Stellar network.



## ✨ What We Are Building
This Next.js application serves as the primary gateway for users and artists. It features:
* **The Gallery:** A responsive, masonry-style layout fetching high-res art metadata from IPFS.
* **Web3 Integration:** Seamless connection to Stellar wallets (like Freighter) for instant, secure transactions.
* **The Patronage Portal:** The UI that interacts with our Soroban smart contracts to route zero-fee micro-donations directly to the artist.

## 🛠️ Tech Stack
* **Framework:** [Next.js](https://nextjs.org/) (App Router)
* **Styling:** [Tailwind CSS](https://tailwindcss.com/)
* **Blockchain Integration:** Stellar SDK, Freighter Wallet API, Soroban RPC
* **Storage:** IPFS (via Pinata)

## 📋 Prerequisites
Before you begin, ensure you have the following installed:
* **Node.js:** v18.x or higher
* **Package Manager:** npm, yarn, or pnpm
* **Wallet:** [Freighter Wallet](https://www.freighter.app/) browser extension (for testing Web3 interactions)

## 🚀 Getting Started (Local Development)

**1. Clone the repository**
```bash
git clone https://github.com/wow-labs/wow-gallery-web.git
cd wow-gallery-web
```

**2. Install dependencies**
```bash
npm install
```

**3. Set up environment variables**
Duplicate the `.env.example` file and rename it to `.env.local`. Fill in the placeholder values (like your IPFS gateway and testnet contract IDs).
```bash
cp .env.example .env.local
```

**4. Run the development server**
```bash
npm run dev
```
Open [http://localhost:3000](http://localhost:3000) with your browser to see the app!

## 📦 Building for Production
To create an optimized production build:
```bash
npm run build
npm run start
```

## 🤝 Contributing

<!-- We are actively funding open-source contributions through **GrantFox**! -->

1. **Check our [CONTRIBUTING.md](https://github.com/WallsOfWonder/wow-gallery-web/blob/main/CONTRIBUTING.md)** for our coding standards and branching strategy.
2. **Find a Task:** Look for issues tagged `good first issue`, `frontend` <!-- , or `grantfox-bounty` -->.
3. **Claim & Build:** Comment on the issue to claim it, fork the repo, and submit a PR!

## 💬 Community & Support
Got questions? Want to discuss a feature? 
<!--* **Discord:** [Join the WoW Labs Server](#)
* **Twitter/X:** [@WoWLabs](#)
* **Email:** hello@wallsofwonder.art-->

## 🔗 Related Repositories
* 🦀 [wow-soroban-contracts](https://github.com/wow-labs/wow-soroban-contracts) - Our Rust-based smart contracts.

## 📄 License
This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
