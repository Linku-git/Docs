# Reward Points Redemption in Morocco with Wafacash/Jibi Rails
*Implementation report + option-by-option flows + what to request from Wafacash*

> **Goal:** You have an app with a rewards points system. This report proposes **multiple redemption options** and explains, for each option:  
> - how it works end-to-end (UX + backend)  
> - what you must implement (ledger, fraud controls, settlement)  
> - what Wafacash/Jibi can typically provide (collection / payout / transfer / wallet rails)

---

## 1) First decision: what do your “points” represent?

### Model A — Closed-loop points (recommended MVP)
Points are redeemable **inside your ecosystem** (partner merchants, vouchers, top-ups, bills). You do **not** promise “cash-out”.

**Benefits**
- Faster to launch
- Lower fraud and compliance complexity
- Clear value proposition if partners are attractive

### Model B — Cash-like rewards (cash-out)
Points can be redeemed to **cash pickup**, **bank transfer**, or **wallet transfer**.

**Benefits**
- Very attractive for users
- Higher retention if rewards are meaningful

**Costs**
- Higher fraud pressure (bonus abuse → immediate cash-out)
- Stronger KYC/limits required
- More operational controls (cancellations, reversals, disputes)

---

## 2) Core architecture you must build (regardless of redemption method)

### 2.1 Rule engine (earning & redemption rules)
Examples:
- 3% cashback at Merchant A (caps + time windows)
- 10 MAD fixed reward on orders ≥ 200 MAD
- Category-based rewards (fuel, groceries, mobility)

Store **the rule snapshot** used for each transaction to keep audits consistent.

### 2.2 Ledger (do not store balance as a single number)
Use a ledger table to record **every credit/debit**:
- `user_points_wallet` (user liability)
- `merchant_funding_clearing` (merchant-funded liability/clearing)
- `platform_commission` (optional)

**Why:** it’s auditable, reversible, and fraud-safe.

### 2.3 Transaction state machine
Typical states:
- `PENDING` → `CONFIRMED` → `SETTLED`
- `REVERSED` (refund / cancel)
- `EXPIRED` (unused payout code)

### 2.4 Reconciliation + settlement
You need per-merchant statements:
- Total sales tracked
- Points redeemed at their store
- Cashback owed (if merchant-funded)
- Net settlement

---

## 3) Redemption options (detailed)

## Option 1 — Pay at partner merchants with points (best UX, “Kenzup-like”)
### What it is
User uses points as payment (full/partial) at a partner merchant.

### User journey
1) User selects **Pay with points**
2) Merchant enters amount (or shows a QR)
3) User confirms in app
4) Points are deducted instantly
5) Merchant gets a confirmation screen/receipt

### How to implement (your side)
- Merchant tooling: web dashboard or “merchant app” to generate QR / confirm
- API:
  - `POST /payments/intents` (merchant_id, amount, expiry)
  - `POST /payments/confirm` (intent_id, auth)
  - `POST /payments/reverse` (refund/cancel)
- Ledger entries:
  - Debit user points
  - Credit merchant clearing / payout (depending on settlement logic)

### What Wafacash/Jibi can provide
If you integrate Jibi merchant rails (depending on contract):
- Merchant acceptance (wallet payments)
- Cash-in/out infrastructure via agencies
- Transaction confirmation + reporting

### Pros / Cons
✅ Great UX + low cash-fraud  
✅ Closed-loop, scalable  
❌ Requires merchant acceptance tooling and onboarding

---

## Option 2 — Pay bills / invoices with points
### What it is
User redeems points to pay a bill (utility, service invoice, etc.).

### User journey
1) Choose biller → enter reference (contract number)
2) Confirm points redemption
3) Receive payment receipt in-app

### How to implement (your side)
- Maintain biller catalog (or fetch from provider)
- API:
  - `GET /billers`
  - `POST /bills/validate` (optional)
  - `POST /bills/pay` (amount, reference)
- Ledger: debit points, record bill payment receipt

### What Wafacash/Jibi can provide
Potential bill-pay rails via wallet ecosystem (depends on what they expose to you):
- Bill payment execution
- Payment receipt / confirmation
- Reconciliation reporting

### Pros / Cons
✅ High perceived value  
✅ Good retention  
❌ Needs strong reconciliation; biller APIs vary

---

## Option 3 — Telecom top-up with points (simple + viral)
### What it is
Redeem points for mobile recharge (own number or someone else).

### User journey
1) Select operator + denomination
2) Confirm redemption
3) Receive recharge confirmation

### How to implement (your side)
- API:
  - `GET /topup/products`
  - `POST /topup/execute`
  - `GET /topup/status`
- Ledger: debit points → record top-up transaction id

### What Wafacash/Jibi can provide
If supported in their rails:
- Top-up execution
- Confirmation + reporting

### Pros / Cons
✅ Low fraud  
✅ Always useful  
❌ Margins can be thin

---

## Option 4 — Cash pickup at Wafacash agencies (most demanded, highest risk)
### What it is
User converts points into **cash** collected at an agency.

### Recommended end-to-end flow
1) User requests cash-out: `X points → X MAD`
2) Backend:
   - Debits points
   - Creates a **payout order** and returns a **withdrawal code/reference**
   - Sets expiry (e.g., 7–14 days)
3) User visits agency with:
   - ID (CIN) + payout code/reference
4) Agency pays cash
5) Backend receives status update: `PAID`

### What you must implement (your side)
- KYC tiers + per-user limits
- Risk engine (velocity checks, suspicious devices, new accounts)
- Cancellation/expiry policy
- “Earn → instant cash-out” throttling

### What to ask Wafacash for (API capability list)
- Create payout order (amount, beneficiary data, expiry)
- Query payout status
- Cancel payout (before pickup)
- Webhook events: `payout.paid`, `payout.expired`, `payout.cancelled`
- Batch payouts (for campaigns)
- Reconciliation files (daily/weekly/monthly)

### Pros / Cons
✅ Users love it  
❌ High fraud pressure + compliance/ops requirements

---

## Option 5 — Transfer rewards to a bank account (cash-out without agency)
### What it is
User redeems points and receives funds to their bank account.

### Implementation models
**Model A:** You can initiate bank payout directly (if contract allows).  
**Model B:** You credit the user’s wallet (e.g., Jibi) then they transfer to their bank themselves.

### What you must implement (your side)
- Name matching controls (if required)
- RIB/IBAN validation
- Failure states + retry logic
- Ledger + settlement

### What Wafacash/Jibi can provide
- Wallet transfer rails
- Potential bank transfer capabilities (contract-dependent)
- Status + reporting

### Pros / Cons
✅ Premium UX if direct  
❌ More contractual/regulatory complexity than closed-loop

---

## Option 6 — “Cash payment at agency” for online orders (great for Morocco cash users)
### What it is
User uses points as a discount in your app, then pays remaining amount **in cash at agency** using a reference code.

### Flow
1) User places order in app
2) Points reduce amount due
3) Backend generates a cash payment reference
4) Customer pays in cash at agency
5) Your backend gets payment confirmation
6) Fulfillment starts

### What you must implement
- Order → reference mapping
- Expiry window
- Webhook processing
- Refund/cancel rules

### What Wafacash can provide
- Create collection reference (order_id, amount, expiry)
- Status query + confirmation callback
- Receipt/reconciliation reporting

### Pros / Cons
✅ Works for e-commerce and services  
✅ Less fraud than cash-out  
❌ Not a “cashback” feel—more like discount + offline payment

---

## Option 7 — Prepaid card redemption (gift-card style)
### What it is
Redeem points into a prepaid card balance (depending on card scheme rules).

### What you implement
- Card issuance/loading workflow
- Balance checks + statements

### What Wafacash can provide
- Prepaid card program options (contract-dependent)
- Reporting

### Pros / Cons
✅ Safer than cash-out  
✅ Great for corporate rewards  
❌ Program availability/integration varies

---

## 4) Recommended redemption roadmap (fastest to ship)

### Phase 1 (MVP, lowest risk)
1) Partner merchant payments with points (QR)
2) Telecom top-ups
3) (Optional) Bill payments

### Phase 2 (growth)
4) Agency cash-collection references for online orders

### Phase 3 (premium)
5) Cash pickup payouts at agencies (strict controls)
6) Bank payouts / wallet payouts

---

## 5) What to request from Wafacash (integration checklist)

### 5.1 API primitives
- **Collection**: create reference, status, cancel/expire, webhooks
- **Payout**: create payout, status, cancel, webhooks
- **Transfer** (if available): initiate + status
- **Wallet rails** (if available): merchant acceptance + transfers

### 5.2 Reconciliation & settlement
- Daily settlement report
- Unique transaction IDs
- Receipt format and proof-of-payment fields
- Dispute and reversal process

### 5.3 Compliance & limits
- Required beneficiary data for payouts (CIN, phone, name, etc.)
- User limits and KYC tiering
- Time-to-expire rules
- Blacklist / suspicious activity handling

### 5.4 Operational rules
- Refund/cancellation rules
- How “expired payout codes” are handled
- Settlement timeline and fees

---

## 6) Implementation blueprint (your app)

### 6.1 Endpoints (suggested)
- `POST /rewards/earn`
- `POST /rewards/redeem`
- `GET /wallet/balance`
- `GET /wallet/ledger`
- `POST /redemptions/merchant-pay`
- `POST /redemptions/topup`
- `POST /redemptions/billpay`
- `POST /redemptions/payout-agency`
- `POST /redemptions/payout-bank`
- `POST /webhooks/wafacash`

### 6.2 Minimum data tables
- `users`
- `wallet_ledger_entries`
- `offers`
- `transactions`
- `redemptions`
- `merchant_settlements`
- `webhook_events` (idempotency)

### 6.3 Fraud controls (minimum)
- Daily/weekly redemption caps
- Device fingerprint + IP anomaly checks
- Earn-to-cashout cooldown
- Manual review queue for large redemptions
- Reversal support

---

## 7) Best practices (to avoid painful issues later)
- **Idempotency keys** for all “create” calls (you + Wafacash webhooks)
- **Webhook verification** and replay protection
- Store the **rule snapshot** used to compute points
- Build a **reversal mechanism** (refunds, chargebacks)
- Maintain **audit logs** (who did what, when)

---

## 8) Quick recommendation (if you want the cleanest launch)
Start with:
- **Merchant redemption (QR)** + **Top-ups**  
Then add:
- **Agency cash-collection for orders**  
Finally (only after strong controls):
- **Agency cash-out payouts** or **bank payouts**

---

### Notes
This report reflects common patterns for Morocco deployments where Wafacash/Jibi-like networks are used for **cash collection**, **payouts**, and **wallet/transfer rails**. Exact API availability and scope depend on your commercial agreement and integration path (direct vs partner/aggregator).
