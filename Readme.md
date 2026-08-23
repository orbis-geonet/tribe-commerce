# Tribe Commerce Architecture

This document explains the full Tribe Commerce flow: offer setup, wallet connection, payment intent creation, Mobile Wallet Adapter signing, Java/Node backend coordination, blockchain settlement, and final activation inside Orbis.

## System Overview

```mermaid
flowchart TD
    App[Android/iOS Orbis app]
    MWA[Mobile Wallet Adapter wallet]
    Java[Java backend]
    Mongo[(MongoDB)]
    Node[Node clone-proxy]
    Contract[Solana tribe payment program]
    Chain[(Solana blockchain)]
    Owner[Tribe owner wallet]
    Clone[Clone node operator wallet]
    Treasury[Treasury wallet]

    App -->|Firebase auth API calls| Java
    Java -->|Read/write users, offers, purchases, payments| Mongo
    Java -->|Internal payment intent/status calls| Node
    Node -->|RPC reads + unsigned tx build| Contract
    App -->|MWA authorize / signAndSendTransactions| MWA
    MWA -->|Signed transaction| Chain
    Chain --> Contract
    Contract -->|Owner cut| Owner
    Contract -->|Clone cut| Clone
    Contract -->|Treasury cut| Treasury
    Node -->|Listen/poll chain logs and tx state| Chain
    Node -->|Mark intent PAID / FAILED / EXPIRED| Mongo
    Node -->|Internal confirmation callback| Java
    Java -->|Activate access, save payment, send receipt emails| Mongo
    App -->|Poll payment status and refresh access| Java
```

Core rule: the app talks to the Java backend only. The Java backend is the public commerce API. The Node worker is an internal payment worker. The app should never call Node payment endpoints or `/internal/crypto/*` directly.

## Components

| Component | Responsibility |
| --- | --- |
| Orbis app | Displays offers, connects wallet with MWA, asks Java to create payment intents, sends backend-built transaction through wallet, polls payment status. |
| Mobile Wallet Adapter | Authorizes the wallet account and signs/sends the unsigned transaction returned by the backend. |
| Java backend | Validates user, tribe, offer, currency, quantity, subscription state, payout wallet, and local activation. |
| MongoDB | Stores users, payout wallets, offers, subscriptions, purchases, payment records, payment refs, notification state, and email state. |
| Node clone-proxy | Builds unsigned Solana transactions, stores blockchain payment intents, watches chain status, confirms paid intents back to Java. |
| Solana program | Executes `payTribe` / SOL payment instructions and performs configured ORBIS distribution. |
| Treasury / clone / owner wallets | Receive the payment distribution on-chain. |

## Offer Setup Flow

```mermaid
sequenceDiagram
    participant OwnerApp as Tribe Owner App
    participant Java as Java Backend
    participant Mongo as MongoDB

    OwnerApp->>Java: GET /payout-wallet
    Java->>Mongo: Load owner payout wallet
    Java-->>OwnerApp: solanaPubkey + ready

    OwnerApp->>Java: POST /payout-wallet
    Note over OwnerApp,Java: Body: { solanaPubkey }
    Java->>Mongo: Save global owner payout wallet
    Java-->>OwnerApp: payout wallet ready

    OwnerApp->>Java: GET /groups/subscription/info
    Note over OwnerApp,Java: Optional Orbis-Coordinates header
    Java->>Java: Resolve native currency and fee distribution
    Java-->>OwnerApp: commission + native currency + USD rate

    OwnerApp->>Java: POST /groups/subscription/{groupKey}
    Note over OwnerApp,Java: Body contains price, currency, type, interval, period
    Java->>Mongo: Save offer
    Java-->>OwnerApp: SubscriptionDto
```

Important owner endpoints:

```http
GET /payout-wallet
POST /payout-wallet
DELETE /payout-wallet

GET /groups/subscription/info
POST /groups/subscription/{groupKey}
PUT /groups/subscription/{groupKey}
DELETE /groups/subscription/{groupKey}/{subscriptionKey}
```

Offer types:

| Type | Meaning |
| --- | --- |
| `ONE_TIME` | Unit purchase. Buyer can purchase repeatedly. No cancel flow. |
| `UNLIMITED` / `INTERVAL` | Subscription-style access. Buyer can subscribe, renew, cancel renewal, and keep access until `endDate`. |

Intervals currently used by the backend:

| Interval | Meaning |
| --- | --- |
| `MONTH` | Monthly duration, multiplied by `period`. |
| `YEAR` | Yearly duration, multiplied by `period`. |

## Wallet / MWA Flow

```mermaid
sequenceDiagram
    participant App as Orbis App
    participant Wallet as MWA Wallet
    participant Java as Java Backend

    App->>Wallet: MWA authorize/connect
    Wallet-->>App: publicKey + authToken + accountLabel
    App->>App: Cache wallet by wallet package

    App->>Java: Create payment intent with cached payerWallet
    Java-->>App: unsignedTxBase64 + ref

    App->>Wallet: MWA signAndSendTransactions(unsignedTxBase64)
    Wallet-->>App: transaction signature

    App->>Java: Poll GET /profile/crypto/payment-status/{ref}
    Java-->>App: PENDING / CONFIRMING / PAID / FAILED / EXPIRED
```

Current app behavior separates wallet setup from payment:

1. User connects the wallet through MWA.
2. App caches the wallet public key and wallet auth token locally.
3. Payment creation happens through Java before signing.
4. MWA is opened again only to sign/send the already-built transaction.

This keeps backend DNS/API calls outside the wallet signing session. If the wallet changes, the wallet rejects signing or returns a different authorization state, and the app should clear the cached wallet and ask the user to reconnect.

## Buyer Payment Entry Points

The buyer loads offers from Java:

```http
GET /groups/subscription/{groupKey}?page=0&size=20
GET /groups/subscription/slug/{slug}?page=0&size=20
```

For subscription-style offers:

```http
POST /profile/subscription/{subscriptionKey}/subscribe?payerWallet={walletPubkey}&coin={ORBIS|SOL}
```

For one-time unit purchases:

```http
POST /profile/purchase/{purchaseKey}/buy?number={quantity}&payerWallet={walletPubkey}&coin={ORBIS|SOL}
```

Both endpoints:

- require Firebase bearer auth
- use query parameters, not a JSON body
- return a backend-generated unsigned Solana transaction
- support `coin=ORBIS` and `coin=SOL`

## Payment Intent Creation

```mermaid
sequenceDiagram
    participant App as Orbis App
    participant Java as Java Backend
    participant Mongo as MongoDB
    participant Node as Node clone-proxy
    participant Program as Solana Program

    App->>Java: subscribe/buy with payerWallet + coin
    Java->>Mongo: Load user, offer, payout wallet, existing purchase/subscription state
    Java->>Java: Validate quantity, currency, access state, owner payout wallet
    Java->>Java: Convert offer currency to USD or SOL amount
    Java->>Node: POST /payments/intent
    Note over Java,Node: Internal only, authenticated with backend secret
    Node->>Program: Fetch program config, mint, treasury, SOL config
    Node->>Node: Calculate ORBIS amount and distribution
    Node->>Mongo: Save payment intent with ref=PENDING
    Node-->>Java: ref + unsignedTxBase64 + amounts + recipients
    Java-->>App: CryptoPaymentDto
```

Java response shape:

```json
{
  "ref": "db064b...",
  "coin": "ORBIS",
  "amountOrbis": "11828900",
  "amountSol": null,
  "amountLamports": null,
  "rate": 11.8289,
  "expiresAt": "2026-08-02T13:17:25.234Z",
  "unsignedTxBase64": "...",
  "recipients": {
    "owner": "...",
    "clone": "...",
    "treasury": "...",
    "ownerAta": "...",
    "cloneAta": "...",
    "treasuryAta": "..."
  },
  "error": null,
  "message": null
}
```

If `error` is present, the app shows `message` and does not open the wallet for signing.

## ORBIS Payment Flow

```mermaid
sequenceDiagram
    participant App as Orbis App
    participant Wallet as MWA Wallet
    participant Java as Java Backend
    participant Node as Node clone-proxy
    participant Program as Solana Program
    participant Buyer as Buyer ORBIS ATA
    participant Owner as Owner ORBIS ATA
    participant Clone as Clone ORBIS ATA
    participant Treasury as Treasury ORBIS ATA

    App->>Java: Create intent coin=ORBIS
    Java->>Node: Internal /payments/intent with priceUsd
    Node->>Program: Build payTribe unsigned transaction
    Node-->>Java: unsignedTxBase64 + ref + ORBIS amount
    Java-->>App: CryptoPaymentDto
    App->>Wallet: signAndSendTransactions(unsignedTxBase64)
    Wallet->>Program: Signed payTribe transaction
    Program->>Buyer: Debit ORBIS
    Program->>Owner: Credit owner cut
    Program->>Clone: Credit clone cut
    Program->>Treasury: Credit treasury cut
    Node->>Program: Detect TribePaymentMade log
    Node->>Node: Validate ref, amount, recipient ATAs
    Node->>Java: POST /internal/crypto/payment-confirmed
    Java->>Java: Activate purchase/subscription
```

For ORBIS:

- buyer must already hold enough ORBIS
- Node validates payer ORBIS balance before returning the transaction
- the smart contract transfers and splits ORBIS in the user-approved transaction
- Node marks the intent `PAID` after it sees and validates the on-chain event

## SOL Payment Flow

```mermaid
sequenceDiagram
    participant App as Orbis App
    participant Wallet as MWA Wallet
    participant Java as Java Backend
    participant Node as Node clone-proxy
    participant Program as Solana Program
    participant Buyer as Buyer SOL Wallet
    participant Treasury as SOL Treasury
    participant Reserve as ORBIS Reserve
    participant Owner as Owner ORBIS ATA
    participant Clone as Clone ORBIS ATA
    participant OrbisTreasury as Treasury ORBIS ATA

    App->>Java: Create intent coin=SOL
    Java->>Java: Convert offer currency to USD, then SOL
    Java->>Node: Internal /payments/intent with amountSol
    Node->>Program: Build payTribeWithSol unsigned transaction
    Node-->>Java: unsignedTxBase64 + ref + SOL/lamports amount
    Java-->>App: CryptoPaymentDto
    App->>Wallet: signAndSendTransactions(unsignedTxBase64)
    Wallet->>Program: Signed SOL payment transaction
    Program->>Buyer: Debit SOL
    Program->>Treasury: Credit SOL treasury
    Program->>Reserve: Use configured ORBIS reserve path
    Program->>Owner: Credit ORBIS owner cut
    Program->>Clone: Credit ORBIS clone cut
    Program->>OrbisTreasury: Credit ORBIS treasury cut
    Node->>Program: Detect payment/distribution state
    Node->>Java: POST /internal/crypto/payment-confirmed
    Java->>Java: Activate purchase/subscription
```

For SOL:

- buyer pays in SOL
- Java converts the offer amount to SOL using the configured/live SOL price path
- Node verifies payer SOL balance with fee buffer
- Node verifies the ORBIS reserve has enough ORBIS for distribution
- the smart contract handles the SOL payment path and ORBIS distribution
- Java only grants access after backend confirmation

## Payment Status Return Flow

```mermaid
sequenceDiagram
    participant App as Orbis App
    participant Java as Java Backend
    participant Node as Node clone-proxy
    participant Mongo as MongoDB

    App->>Java: GET /profile/crypto/payment-status/{ref}
    Java->>Node: GET /payments/status/{ref}
    Node->>Mongo: Load payment intent
    Node-->>Java: PENDING / PAID / FAILED / EXPIRED
    Java->>Mongo: If PAID, finalize local user purchase/subscription
    Java-->>App: CryptoPaymentStatusDto
    App->>Java: Refresh offers, subscriptions, purchases
```

Status meanings:

| Status | App behavior |
| --- | --- |
| `PENDING` | Keep polling. |
| `CONFIRMING` | Java is finalizing local records; keep polling. |
| `PAID` | Show success and refresh access. |
| `EXPIRED` | Stop and let user start a new payment. |
| `FAILED` | Show backend `message` and stop. |

Recommended app polling:

- wait 2 seconds after wallet returns
- poll every 3 seconds
- stop after about 2 minutes
- show a pending-confirmation message with the `ref` if still not final

## Final Activation

After Node marks the blockchain intent `PAID`, Java finalizes the commerce action:

| Offer kind | Java finalization |
| --- | --- |
| Subscription | Sets or extends `startDate` / `endDate`, status `ACTIVATED`, clears pending renewal ref, saves payment. |
| Renewal | Extends from existing `endDate` if still active; otherwise extends from current server time. |
| One-time purchase | Marks purchase `FINISHED`, creates purchase codes, saves payment. |

Java also stores:

- `paymentRef`
- transaction signature
- Solscan URL
- Solana cluster
- owner / clone / treasury cut values
- payment status
- receipt email data

## Currency and Pricing

Offer price is stored in the offer currency. During payment:

```mermaid
flowchart LR
    Offer[Offer price + currency] --> Java[Java conversion]
    Java -->|ORBIS payment| USD[USD amount]
    Java -->|SOL payment| SolPrice[USD amount / SOL USD price]
    USD --> Node[Node ORBIS quote]
    SolPrice --> Node
    Node --> ChainAmount[Raw token or lamport amount]
```

Key points:

- the owner can create offers in supported backend currencies
- Java converts non-USD prices before asking Node to build a transaction
- ORBIS payment uses USD value to compute ORBIS raw amount
- SOL payment converts the offer price to SOL/lamports
- blockchain distribution values returned by backend are the source of truth for receipt display

## Endpoint Summary

Public or app-facing Java endpoints:

```http
GET  /groups/subscription/{groupKey}
GET  /groups/subscription/slug/{slug}
GET  /groups/subscription/one/{subscriptionKey}

GET  /payout-wallet
POST /payout-wallet
DELETE /payout-wallet

GET  /groups/subscription/info
POST /groups/subscription/{groupKey}
PUT  /groups/subscription/{groupKey}
DELETE /groups/subscription/{groupKey}/{subscriptionKey}

POST /profile/subscription/{subscriptionKey}/subscribe?payerWallet={walletPubkey}&coin={ORBIS|SOL}
POST /profile/subscription/{subscriptionKey}/unsubscribe
GET  /profile/subscriptions

POST /profile/purchase/{purchaseKey}/buy?number={quantity}&payerWallet={walletPubkey}&coin={ORBIS|SOL}
GET  /profile/purchases

GET  /profile/crypto/payment-status/{ref}
```

Internal-only endpoints:

```http
POST /payments/intent
GET  /payments/status/{ref}
POST /internal/crypto/payment-confirmed
```

## Operational Requirements

For the payment system to work:

- Java must have the correct `NODEJS_WORKER_URL`.
- Java and Node must share the internal API secret.
- Node must point to the correct Solana RPC and program ID.
- The on-chain global config must exist.
- The ORBIS mint and treasury must match the intended cluster.
- The SOL payment config must exist for SOL payments.
- The ORBIS reserve must be funded for SOL payments.
- Tribe owners must have a valid payout wallet.
- Buyer wallet cluster must match the backend cluster.

## Failure Points

| Failure | Where it appears | Typical cause |
| --- | --- | --- |
| Wallet not connected | App before intent creation | No cached MWA wallet or wallet changed. |
| No unsigned transaction | App after create intent | Backend rejected payment setup. |
| `INSUFFICIENT_ORBIS` | Create intent response | Buyer ORBIS balance too low. |
| `INSUFFICIENT_SOL` | Create intent response | Buyer SOL balance too low for amount plus fees. |
| `INSUFFICIENT_ORBIS_RESERVE` | Create intent response | SOL payment reserve not funded. |
| `PENDING` too long | Status polling | Chain confirmation or listener delay. |
| `FAILED` | Status polling | SOL distribution failed after payment receipt. |
| Java 409 after payment | App status/finalization | Chain paid, but local Java record could not be finalized. |

## Responsibility Boundary

The app is responsible for UX, wallet authorization, and wallet transaction submission.

Java is responsible for commerce rules, local records, currency conversion, access activation, notifications, and emails.

Node is responsible for blockchain payment intent construction, chain observation, and payment intent state.

The Solana program is responsible for enforcing on-chain payment and distribution rules.
