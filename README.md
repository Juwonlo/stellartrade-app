# stellartrade-app

> StellarTrade frontend — Next.js trading interface for real-world assets on Stellar.

---

## Overview

The user-facing trading platform. Users connect their Stellar wallet, complete KYC, and trade tokenized real-world assets using USDC. Built with Next.js 14 and TypeScript.

---

## Structure

```
stellartrade-app/
├── app/                    # Next.js 14 app router
│   ├── (auth)/             # KYC and onboarding flows
│   ├── trade/              # Asset browser and swap interface
│   ├── portfolio/          # User portfolio and P&L
│   ├── yield/              # Yield products dashboard
│   ├── discover/           # Ecosystem discovery layer
│   └── layout.tsx
├── components/
│   ├── wallet/             # Freighter + Albedo wallet connection
│   ├── swap/               # Swap interface components
│   ├── portfolio/          # Portfolio display components
│   ├── charts/             # Price charts
│   └── ui/                 # Shared UI components
├── lib/
│   ├── stellar.ts          # Stellar SDK helpers
│   ├── freighter.ts        # Freighter wallet integration
│   ├── horizon.ts          # Horizon API client
│   └── contracts.ts        # Soroban contract bindings
├── hooks/
│   ├── useWallet.ts        # Wallet connection state
│   ├── usePortfolio.ts     # User portfolio data
│   ├── useAssets.ts        # Available asset list
│   └── usePrices.ts        # Real-time price feeds
├── types/                  # TypeScript type definitions
├── public/                 # Static assets
└── styles/                 # Global styles
```

---

## Key Pages

| Route | Description |
|---|---|
| `/` | Landing page — asset prices, connect wallet CTA |
| `/trade` | Asset browser + swap interface |
| `/trade/[asset]` | Individual asset page with chart and swap |
| `/portfolio` | User's holdings, P&L, transaction history |
| `/yield` | Available yield products with APY |
| `/discover` | Stellar RWA ecosystem aggregator |
| `/onboarding` | KYC flow (Tier 1 and Tier 2) |

---

## Design Principles

- Mobile-first — target users are on mobile in emerging markets
- Three taps maximum to complete any trade
- Prices always in USD — never raw token amounts
- No jargon — "Buy Apple stock" not "Swap USDC/bAAPL"
- Clear fee breakdown before every transaction

---

## Getting Started

```bash
# Install dependencies
npm install

# Copy environment variables
cp .env.example .env.local

# Run development server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000)

---

## Environment Variables

```env
NEXT_PUBLIC_STELLAR_NETWORK=testnet
NEXT_PUBLIC_HORIZON_URL=https://horizon-testnet.stellar.org
NEXT_PUBLIC_SOROBAN_RPC_URL=https://soroban-testnet.stellar.org:443
NEXT_PUBLIC_TRADE_ROUTER_CONTRACT=
NEXT_PUBLIC_ASSET_REGISTRY_CONTRACT=
NEXT_PUBLIC_YIELD_VAULT_CONTRACT=
NEXT_PUBLIC_KYC_PROVIDER_URL=
API_URL=http://localhost:3001
```

---

## Related Repos

- [stellartrade-contracts](https://github.com/Juwonlo/stellartrade-contracts) — Soroban contracts this app calls
- [stellartrade-api](https://github.com/Juwonlo/stellartrade-api) — Backend API this app queries
