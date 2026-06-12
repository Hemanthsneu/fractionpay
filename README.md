# FractionPay 💳

**Your portfolio is your payment method.**

Pay for anything by micro-liquidating tokenized real-world assets (T-bills, gold, real estate). An AI agent picks the optimal asset, swaps it to USDC, and settles the merchant — all from one NFC tap.

## How It Works

```
📱 Tap NFC card → Browser opens → ENS resolves merchant →
   AI agent optimizes → LI.FI Composer swaps atomically →
   ✅ Merchant receives USDC
```

## Architecture

```
NFC/QR → Next.js PWA → Dynamic (auth) + ENS (identity)
       → Agent Economy: BigQuery ranks ERC-8004 agents → x402 pays for optimization
       → LI.FI Composer: approve → swap (Uniswap API) → settle USDC
       → Smart Contracts: FractionPay.sol + Chainlink Price Feeds
       → Arc (settlement) + Base Sepolia (agent payments)
```

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | Next.js 16, Tailwind, Framer Motion, PWA |
| Auth | Dynamic SDK + Privy Agent Wallet |
| Identity | ENS names + text records + NFC cards |
| Payments | LI.FI Composer, x402 protocol |
| Swaps | Uniswap API |
| Data | Chainlink Price Feeds, Google BigQuery |
| Agents | ERC-8004 (identity + reputation) |
| Verification | World ID |
| Contracts | Solidity, Foundry, Arc + Base Sepolia |

## Project Structure

```
fractionpay/
├── app/                  # Next.js PWA frontend
│   ├── src/app/          # Pages (dashboard, payment, agents)
│   ├── src/components/   # React components
│   ├── src/hooks/        # Custom hooks (ENS, Composer, etc.)
│   └── src/lib/          # Utilities & constants
├── contracts/            # Foundry smart contracts
│   ├── src/              # Solidity source (FractionPay.sol, MockRWA.sol)
│   ├── script/           # Deployment scripts
│   └── test/             # Contract tests
├── prep/                 # Pre-hackathon prototypes & research
│   ├── x402-test/        # x402 payment loop prototype
│   ├── bigquery/         # ERC-8004 exploration queries
│   └── agent-card.json   # ERC-8004 agent card draft
└── .env.example          # Environment variable template
```

## Prize Tracks

Targeting 9 sponsor tracks at ETHGlobal New York 2026:

- **Google Cloud** — BigQuery + ERC-8004 agent economy
- **ENS** — NFC cards as physical ENS resolvers + AI agent ENS identity
- **LI.FI** — Agentic workflows with Composer
- **Chainlink** — CRE workflow + Price Feeds
- **Uniswap** — Best API integration
- **Arc (Circle)** — Programmable USDC settlement
- **Dynamic** — Wallet auth + Flow
- **Privy** — AI agent wallet
- **World** — World ID sybil resistance

## Setup

```bash
# 1. Clone and install
git clone https://github.com/<your-username>/fractionpay.git
cd fractionpay

# 2. Frontend
cd app && npm install

# 3. Contracts
cd ../contracts
export PATH="$HOME/.foundry/bin:$PATH"
forge build

# 4. Environment
cp .env.example .env
# Fill in API keys (see PREP_NOTES.md for the full list)
```

## License

MIT
