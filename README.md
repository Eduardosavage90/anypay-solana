# AnyPay Solana

Pay with any Solana token (**SOL, USDC, JUP, BONK, RAY, WIF, PYTH**) at physical or online stores priced in local fiat currencies (**EUR, USD, BRL, NGN, GBP, CAD, AUD, JPY**), with instant USDC settlement and CoinGecko DEX liquidity protection.

## Live Deployment
- **Live App:** https://web-dun-chi-vsexmfmdnm.vercel.app
- **GitHub Repository:** https://github.com/Eduardosavage90/anypay-solana
- **Track:** Consumer Apps Track (CoinGecko API Long Tail Hackathon)

## How CoinGecko API is Used
- **Real-Time Multi-Currency Pricing (`/api/v3/simple/price`):** Fetches live exchange rates across 8 fiat currencies (`EUR`, `USD`, `GBP`, `BRL`, `NGN`, `CAD`, `AUD`, `JPY`) for `SOL`, `USDC`, `JUP`, `BONK`, `RAY`, `WIF`, and `PYTH`.
- **DEX Liquidity Guard:** Validates Solana DEX pool depth (`$9.8M` to `$95M`) before generating checkout quotes to prevent slippage.
- **Attribution:** Market data powered by CoinGecko API.

## How Solana is Used
- **Solana Pay Standard (`solana:<recipient>?amount=...&spl-token=...`):** Generates compliant Solana Pay payment URIs for Phantom, Solflare, Backpack, and Solana Seeker.
- **Live Solana Mainnet RPC (`getSlot`):** Connects directly to Solana Mainnet RPC to verify network readiness.

## Local Setup
1. Copy `.env.example` to `.env` (no API key required for public endpoints).
2. Run `npx serve web` or open `web/index.html` in any browser.
