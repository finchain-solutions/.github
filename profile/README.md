# FinChain Solutions

We build software for companies that move money: payment providers, fintech startups, crypto businesses, and the marketplaces and banks that work with them.

A small team of senior engineers in Kyiv and London. You talk directly to the person who writes the code.

### What we work on

- **Payments:** gateways, orchestration, payouts, card issuing, open banking
- **Fintech and banking:** core ledgers, neobanks, lending, trading, embedded finance
- **Web3:** crypto payment gateways, MPC and smart-account wallets, exchanges, stablecoins, real-world asset tokenisation
- **Blockchain:** smart contracts, security reviews, L2 and cross-chain integration
- **Compliance engineering:** KYC/KYB, AML monitoring, travel rule, PCI DSS, DORA

### Open source

Reference implementations of common payment, fintech and Web3 problems. Each has tests and a README that states what it does not cover.

| Project | What it is |
| --- | --- |
| [affiliate-payouts](https://github.com/finchain-solutions/affiliate-payouts) | Mass payouts in USDC for affiliate networks: two-person approval, address checks, no double payments, reconciliation. [Live demo](https://finchain-solutions.github.io/affiliate-payouts/) (TypeScript, PostgreSQL) |
| [hyperliquid-trading-terminal](https://github.com/finchain-solutions/hyperliquid-trading-terminal) | Trading interface for Hyperliquid perpetuals: demo on live prices, risk checks before signing, optional builder fee (TypeScript, React) |
| [withdrawal-guard](https://github.com/finchain-solutions/withdrawal-guard) | Withdrawal policy engine in front of the signer: limits, cooling-off, human approvals, kill switch (Python) |
| [rwa-fund-kit](https://github.com/finchain-solutions/rwa-fund-kit) | Contracts for a tokenised fund: permissioned shares, USDC subscriptions at NAV, income (Solidity, Foundry) |
| [payout-ledger](https://github.com/finchain-solutions/payout-ledger) | Double-entry ledger and payout engine for marketplaces and PayFacs (TypeScript, Postgres) |
| [aml-transaction-monitor](https://github.com/finchain-solutions/aml-transaction-monitor) | Sanctions screening, behaviour rules, case management and an AI investigator under human control (Python) |
| [stablecoin-escrow](https://github.com/finchain-solutions/stablecoin-escrow) | USDC/USDT escrow contract with arbitration and gasless signatures (Solidity, Foundry) |
| [stablecoin-payment-gateway](https://github.com/finchain-solutions/stablecoin-payment-gateway) | Self-hosted USDC/USDT gateway: invoices, confirmations, reorgs, signed webhooks (Python) |
| [agent-spend-guard](https://github.com/finchain-solutions/agent-spend-guard) | Spending limits, approvals and single-use mandates for AI agents that pay (Python) |
| [ai-collections-agent](https://github.com/finchain-solutions/ai-collections-agent) | Overdue-invoice reminders, reply triage and disputes with an AI agent (Python) |
| [payment-reliability-kit](https://github.com/finchain-solutions/payment-reliability-kit) | Idempotency, UNKNOWN state for PSP timeouts and reconciliation (Python) |
| [payment-gateway](https://github.com/finchain-solutions/payment-gateway) | Reference payment gateway: provider failover, double-entry ledger, safe refunds, simulated providers (Python) |
| [payment-webhook-verifier](https://github.com/finchain-solutions/payment-webhook-verifier) | Checks webhook signatures from Stripe, Adyen, Checkout.com, Square, Paddle and GoCardless, with an inbox that handles duplicates and crashes (Python) |
| [payment-idempotency](https://github.com/finchain-solutions/payment-idempotency) | Idempotency keys for payment APIs in one small file (Python) |
| [payment-reconciliation](https://github.com/finchain-solutions/payment-reconciliation) | Matches your ledger against a provider's settlement file and lists every difference (Python) |

### How we build

- Reconciliation, idempotency and failure handling go into the first version, not a later fix.
- A weekly demo of working software and a written update every week.
- The code lives in your repository from day one, and the contract assigns all rights to you.

### Worth reading

- [Idempotency in payment APIs: the bug that charges customers twice](https://finchain-solutions.com/en/insights/payment-idempotency/)
- [Stablecoin payments for businesses: architecture, risks and what to build first](https://finchain-solutions.com/en/insights/stablecoin-payments-architecture/)
- [Custodial, MPC or smart account: choosing a wallet architecture](https://finchain-solutions.com/en/insights/wallet-architecture/)
- [Preparing smart contracts for an audit: what auditors wish you did](https://finchain-solutions.com/en/insights/smart-contract-audit-prep/)
- [Free checklists: payment launch, smart contract pre-audit, MiCA readiness, PSP selection](https://finchain-solutions.com/en/resources/)

### Get in touch

[Website](https://finchain-solutions.com/en/) · [Start a project](https://finchain-solutions.com/en/contact/) · [LinkedIn](https://www.linkedin.com/company/finchain-solutions/) · info@finchain-solutions.com
