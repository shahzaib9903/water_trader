# WaterTrader.com — Platform Specification

## 1. Executive Summary

WaterTrader.com is an anonymous, intra-district marketplace where growers within the same water district can buy and sell agricultural surface water allocations. The platform uses an eBay-style auction model with open ascending bids, plus a Buy Now option. Buyer and seller identities are never revealed to each other through the platform.

WaterTrader.com acts as the authorized agent for both parties — submitting district paperwork, handling escrow, and processing payments. All money flows through WaterTrader.com, so bank statements show only the platform, not the counterparty. The platform auto-generates the district's official transfer paperwork (e.g., WWD 554) upon deal completion.

Transaction values typically range from $10,000 to $500,000+ per deal. The platform connects three key participants:

- Growers who buy and sell water allocations (a single account can do both)
- Platform Admins who curate district data, manage users, and oversee transactions
- District Officials who verify accounts and process transfer requests

The platform enforces a configurable layer of district oversight: an admin-configurable setting determines whether all listings must be district-verified before publishing (Mode A, default) or whether listings can publish immediately with unverified listings displaying as "Unverified" while district-verified listings receive a blue checkmark badge (Mode B). Every completed transaction's transfer paperwork is submitted to the district for processing.

### Key Capabilities

- Single user account that can both buy and sell (capabilities unlocked via verification)
- District account management (one-to-many: users hold multiple accounts across districts)
- eBay-style open ascending auctions with Buy Now and combined modes
- Anonymous marketplace with API-level anonymity enforcement
- Configurable listing verification (Mode A: district-required, Mode B: district-optional with verification badges)
- High-value escrow payments via Stripe Treasury (wire/ACH primary, credit card ≤$25K)
- 14-day delivery confirmation window with dispute resolution
- Auto-generated district transfer forms (e.g., Westlands WWD 554)
- Four-document transaction stack: Legal Agreement, District Transfer Form, Agent Authorization Form, Transaction Receipt — with DocuSign e-signatures
- Real-time auction updates via Socket.IO (bid updates, outbid alerts, timers)
- Tiered SMS-based 2FA for high-value actions
- Multi-channel notifications (email, in-app, SMS) with saved search alerts
- Admin dashboards with district configuration, runtime-configurable platform settings, audit trails, and compliance reporting

---

## 2. User Accounts & Verification Tiers

WaterTrader.com uses a single account model. Every user starts as a Registered User. Buying and selling are capabilities unlocked through verification, not separate roles. A single account can both buy and sell.

### Verification Tiers

| Tier | Capabilities | Requirements |
|------|-------------|--------------|
| Registered User | Browse marketplace (login required), view listings, view auction prices, explore districts | Email + password + phone verification |
| Verified User | All above + bid on auctions, Buy Now purchases, save watchlist, create saved search alerts | At least one district account approved (admin-approved or district-verified) |
| Verified Seller | All above + create listings, receive payouts, view earnings | Stripe Connect KYC onboarding completed (one-time) |
| Platform Admin | Full system access: user management, district configuration, transaction oversight, audit logs, system configuration, reporting | Assigned internally |
| District Official | Verify user district accounts, verify listing water availability, process transfer requests | Phase 1: email with tokenized links. Phase 2: dedicated portal |

A grower who sells excess water in a wet year might buy water in a dry year — they do not need separate accounts.

### District Accounts

Users have a one-to-many relationship with district accounts. A single grower can have multiple account numbers and account names (LLCs, trusts, partnerships) across one or more districts. This reflects reality: a grower may have multiple parcels, each with its own district account number and potentially held under different legal entities.

For each district account, the user provides:

- **Water district** — selected from admin-maintained dropdown
- **District account number** — the identifier the district uses (e.g., WWD account number)
- **Account name** — the legal name on that account (may differ from user's personal name, e.g., "Smith Family Farms LLC")

Each district account is approved by admin (primary path) or optionally verified by the district when admin triggers the check (secondary path). District verification is only required when a user wants to sell or bid — not for browsing. Users can only transact within districts where they have at least one approved account.

---

## 3. Platform Features

### 3.1 Authentication & User Onboarding

**Overview:** Users register with email, password, and phone number. Both email and phone are verified during registration. The phone number serves dual purposes: two-factor authentication for high-value actions, and SMS notifications for marketplace alerts.

**Key Workflows:**

- Email/password registration with email verification link and phone SMS verification
- JWT-based authentication (access + refresh tokens)
- Password reset via email with time-limited tokens (all existing sessions invalidated on reset)
- District account creation and verification (see Section 2)
- Seller capability: Stripe Connect KYC onboarding (triggered at first listing attempt, one-time only)
- Tiered 2FA via SMS (see Section 3.12)
- Account lockout after repeated failed login attempts (configurable, default: 5)

### 3.2 User Management

**Overview:** Users manage their profiles, district accounts, and view dashboards tailored to their activity. A single unified dashboard serves both buying and selling activity.

**District Accounts Panel:** All district accounts grouped by district, with verification status for each. Users can add new district accounts at any time. Example display:

```
Westlands Water District:
  • Acct #12345 — John Smith (Personal) — Verified
  • Acct #12346 — Smith Family Farms LLC — Verified
  • Acct #12400 — Smith Irrevocable Trust — Pending
San Luis Water District:
  • Acct #5567 — Smith Family Farms LLC — Verified
```

**Buyer Activity:** Active bids (with bid status and outbid alerts), auctions won with escrow funding deadlines, pending transfers (district processing status), delivery confirmation (14-day window with "Confirm Delivery" button), completed purchases (district, volume, price/AF, total paid, date — no seller identity).

**Seller Activity:** Active listings (real-time bid count, current high bid, auction time remaining, watchers), pending verification, under contract (escrow status), pending district transfer, completed sales (district, volume, final price/AF, total received after fee, date — no buyer identity), earnings summary (total earnings, fees paid, pending payouts, payout history).

**Account Features:** Profile management (name, email, phone, address), notification preferences per channel (email/SMS/in-app), saved search management, 2FA settings (optional for login, always required for high-value actions), soft-delete account deactivation with data retention.

### 3.3 Listings & Marketplace

**Overview:** Verified sellers create listings for their water allocations. Listing verification is admin-configurable: in Mode A (default), all listings must be district-verified before publishing; in Mode B, listings publish immediately as "unverified" while district-verified listings display a blue checkmark badge. The marketplace is anonymous — seller identity is never revealed. Listings support three sale modes: Auction, Buy Now, or Auction with Buy Now. Sellers must provide a credit card at listing time to cover a cancellation fee if they cancel.

**Listing Fields:**

| Field | Description | Maps to District Form |
|-------|-------------|----------------------|
| District Account | Seller selects from verified district accounts (determines district, account number, and Transferor name) | Transferor name + Account No. + District |
| Water Year | Dropdown, defaults to current water year (Oct 1 – Sep 30) | Water Year |
| Water Type | Admin-curated dropdown per district + "Other — specify" option (flagged for admin review) | Type of water |
| Volume (Acre-Feet) | Number of acre-feet for sale | Acre-feet |
| Sale Mode | Buy Now, Auction, or Auction with Buy Now | N/A |
| Price per Acre-Foot | Buy Now: fixed price. Auction: starting bid. Total auto-calculated. | N/A |
| Buy Now Price/AF | Optional. For Auction with Buy Now mode only. Must exceed starting bid. | N/A |
| Reserve Price/AF | Optional. Hidden from buyers. Auction ends without sale if not met. | N/A |
| Auction Duration | Auction only: 7, 14, or 30 days | N/A |
| Delivery Period | Start and end dates within the water year | N/A |
| Supporting Documents | Allocation notice from BOR/district. Additional docs optional. | N/A |
| Description (Optional) | Free text. Must NOT contain identifying information. Anonymity warning displayed. | N/A |

**Anonymity Enforcement:** The description field must never contain the seller's name, farm name, or identifying information. A prominent warning is displayed: "Do not include your name or farm name in the description. All listings are anonymous." Auto-scanning for common identifiers (names matching the seller's profile) flags submissions before publication. Anonymity is enforced at the API level — counterparty identity is never in response payloads for buyer/seller endpoints.

**Listing Verification (District Check):**

The platform supports two verification modes, configured by admin via `PlatformSetting`:

**Mode A — District Required (default):**

1. Seller completes listing form (provides credit card for cancellation fee), sees anonymous preview
2. Seller submits → status changes to "Pending Verification"
3. Platform emails district: "A verified seller has submitted a listing for [volume] AF of [water type] in Water Year [year]. Please verify this water is available for transfer." Allocation documents attached.
4. Email includes tokenized single-use approve/reject links (30-day expiry)
5. Approved → listing goes live with "District Verified" badge, auction timer starts (if applicable), seller notified
6. Rejected → listing marked Rejected with reason, seller notified, can update docs and resubmit (resubmission requires admin review first)
7. No response → automated reminder at 7 days, admin alerted after 3 reminders, admin follows up by phone

**Mode B — District Optional:**

1. Seller completes listing form (provides credit card for cancellation fee), sees anonymous preview
2. Seller submits → listing goes live immediately as "Unverified"
3. District verification email sent in the background (same flow as Mode A)
4. Approved → listing gains blue checkmark "District Verified" badge, seller notified
5. Rejected → listing removed from marketplace (Rejected status), seller notified with reason

Mode changes apply to new listings only — existing listings retain their state.

Sellers can build draft listings while awaiting first-time seller verification (Stripe Connect). The platform queues and auto-submits once verification completes.

**Listing Lifecycle:**

| Status | Description |
|--------|-------------|
| Draft | Created but not submitted. Seller can edit freely. |
| Pending Verification | (Mode A only) Submitted to district for availability check. Cannot be edited. |
| Published (Active) | Live on marketplace. In Mode A, all Published listings are district-verified. In Mode B, may be verified (blue checkmark) or unverified. |
| Rejected | District rejected. Seller can update docs and resubmit. |
| Pending Admin Review | Seller resubmitted after rejection. Awaiting admin review before re-sending to district. |
| Under Contract | Buyer committed (auction won or Buy Now). Escrow funding in progress. Removed from marketplace. |
| Pending District Transfer | Escrow funded. Transfer request submitted to district for processing. |
| Sold | Transfer complete. Delivery confirmed. Escrow released. Listing permanently closed. |
| Expired | Auction ended with no bids or reserve not met. Seller can relist. |
| Cancelled | Seller withdrew the listing. Only allowed before escrow is funded. |

**Listing Management:**

- **Editing:** Allowed in Draft status only. Once submitted or live with active bids, locked. Price reductions on Buy Now listings are allowed (but not increases).
- **Cancellation:** Allowed before escrow is funded. All seller-initiated cancellations trigger a cancellation fee charged to the card saved at listing time (configurable via `PlatformSetting`). Fee is NOT charged for drafts, district-rejected listings, or admin-initiated cancellations. Cancelling with active bids requires 2FA.
- **Cancellation Fee:** Sellers must provide a credit card (Stripe SetupIntent) at listing creation. If the listing is cancelled, the fee is charged. If the listing sells, the card is detached.
- **Relisting:** After expired auction, seller can relist with new terms. No re-verification needed if same water year and volume.

**Marketplace Browse:**

The marketplace requires authentication — there is no public browsing. Users must be logged in and have a verified account to view active listings.

- Default view: Listings within the user's affiliated district(s)
- Cross-district browsing: Users can browse other districts for price comparison, but bid/buy buttons are only active for listings in their own district(s). Other district listings display: "You are not affiliated with this district. Verify your account to participate."
- Listing cards show: District name, water year, water type, volume (AF), pricing (current bid or Buy Now price), auction status/timer, delivery period, "Verified Seller — [District Name]", and verification badge (Mode B: blue checkmark "District Verified" or "Unverified" label)
- No identifying seller information on any screen

**Saved Listings / Watchlist:** Authenticated users can bookmark listings and manage their watchlist from the dashboard.

### 3.4 Search & Filtering

**Overview:** For MVP, search is deliberately simplified. With a handful of districts and dozens of listings at launch, a simple district filter with sorting is sufficient. No search engine is required.

**Marketplace Browse:**

- **Filter:** Select a district from dropdown. Defaults to user's primary district if they have one.
- **Sort:** Price per AF (low/high), newest listed, auction ending soonest, volume.
- No advanced search, no keyword search, no map view for MVP. Additional filters and full-text search (MeiliSearch) will be added in Phase 2 when listing volume justifies it.

**Saved Search / Alert System:** Buyers can create saved searches that trigger SMS or email alerts when a matching listing goes live. A saved search includes:

- District(s) to monitor
- Volume range (min/max acre-feet)
- Price range (max price per AF)
- Water type (optional)
- Notification method (SMS, email, or both)

When a new listing goes live matching saved search criteria, the buyer gets an alert immediately. This is the primary engagement tool for keeping passive buyers connected between visits.

### 3.5 District Approval & Management

**Overview:** Districts are involved at three touchpoints: (1) user account verification, (2) listing verification, and (3) transfer processing. All district data is admin-curated — districts do not manage data in the system. Districts participate only via email responses to specific requests.

**District Entity:**

| Field | Description |
|-------|-------------|
| District Name | Official name (e.g., Westlands Water District) |
| District Type | Irrigation district, water district, water storage district, reclamation district, mutual water company |
| Project Affiliation | CVP, SWP, or both |
| Contract Type | Agricultural, settlement, exchange |
| Transfer Policy | Whether and how the district allows intra-district transfers |
| Water Types Available | Admin-configured list of transferable water types (separate entity) |
| Contact — Name | General manager or designated contact person |
| Contact — Email | For verification emails and transfer requests |
| Contact — Phone | For admin follow-up calls |
| Contact — Mailing Address | Some districts require formal letters |
| Board Meeting Schedule | If transfers require board approval (helps set timeline expectations) |
| Transfer Form Template | The district's official transfer form (e.g., WWD 554) uploaded for auto-generation |
| Geographic Area | County and approximate service area |
| Active/Inactive | Whether the district is currently active on the platform |

**Water Types (Per District):** Water types are a separate entity with a many-to-one relationship to districts. Fields: name, description (optional helper text), sort order, active flag. The listing form dropdown pulls water types for the seller's selected district. An "Other — specify" option is always appended; custom entries are flagged for admin review and may be added to the district's list.

**District Account Verification:**

1. User adds a district account (district + account number + account name) — account created as pending
2. **Primary path:** Admin reviews and approves the account directly from the admin dashboard (no district email needed). Account status → `admin_approved`.
3. **Secondary path (optional):** If admin determines district confirmation is needed, admin manually triggers a district verification email. District confirms or rejects via tokenized link. Account status → `district_verified` on approval.
4. District verification, when triggered, typically responds same day to within one week. Reminder emails sent if no response.
5. Either `admin_approved` or `district_verified` → user can sell or bid within that district. Browsing does not require verification.

**Transfer Processing (Post-Sale):**

1. Escrow funded → listing moves to "Pending District Transfer"
2. Platform auto-generates district's official transfer form (e.g., WWD 554) pre-filled with all required information
3. WaterTrader.com, as authorized agent for both parties, submits the transfer request to the district
4. District receives: completed transfer form, both party names and account numbers, volume, water year, water type, supporting docs
5. District reviews and processes (typical timeline: 1–4 weeks for intra-district)
6. Approved → water reallocated in district's system, both parties notified, 14-day delivery confirmation begins
7. Rejected → buyer receives full ACH refund (wire fees non-refundable), listing returns to Published, seller notified with reason

Phase 2: Dedicated District Portal — district officials log in, view all requests, approve/reject with notes, view history.

### 3.6 Payments & Escrow

**Overview:** High-value payment processing using Stripe Connect for seller accounts and Stripe Treasury for escrow. Wire and ACH are the primary payment methods for large deals. Credit card is supported for deals under $25,000 (configurable) with a buyer-paid convenience fee. Full payment only for MVP.

**Architecture:**

- Single platform Treasury account holds all escrow funds
- Stripe Connect accounts for each verified seller (handles payouts)
- Configurable platform fee deducted from seller payout (percentage-based, configurable via `PlatformSetting`). Seller sees NET amount in listing portal. Buyer sees listed price; processing fees added on top.

**Transaction Flow:**

```
Buyer wins auction or clicks Buy Now
         │
         ▼
Buyer selects receiving district account (Transferee)
Listing moves to "Under Contract"
         │
         ▼
48-HOUR ESCROW FUNDING WINDOW
Buyer pays via wire, ACH, or credit card (CC ≤ $25K only)
         │
    ┌────┴─────┐
    ▼          ▼
 Funded    Not funded in 48 hrs
    │          │
    │          ▼
    │     Deal offered to next
    │     highest bidder (48 hrs)
    │     or listing returns to Published
    │
    ▼
Platform Treasury (escrow)
Listing → "Pending District Transfer"
Platform auto-generates district form
Submits transfer to district
         │
    ┌────┴─────┐
    ▼          ▼
 Approved   Rejected
    │          │
    │          ▼
    │     ACH refund to buyer
    │     (wire fees non-refundable)
    │     Listing → Published
    │
    ▼
14-DAY DELIVERY CONFIRMATION
    │
    ├─ Buyer confirms delivery → Escrow released
    ├─ 14 days elapse, no dispute → Escrow auto-released
    └─ Buyer raises dispute → Escrow held, admin investigates
         │
         ▼
Seller payout via Stripe Connect
(total minus platform fee)
Listing → "Sold"
```

**Payment Methods:**

| Method | Deal Size | Processing Time | Buyer Fee | Funds Flow |
|--------|-----------|----------------|-----------|-----------|
| Wire transfer | Any | 1–3 days | None | Buyer's bank → Treasury |
| ACH | Any | 3–5 days | None | Buyer's bank → Treasury (via Financial Connections) |
| Credit card | ≤ $25,000 | Near-instant | Convenience fee (2.9% + $0.30) | Card → Platform Balance → Treasury (InboundTransfer) |

The $25,000 credit card threshold is configurable by admin. Wire and ACH processing fees are absorbed by the platform. Credit card convenience fees are charged to the buyer on top of the transaction amount and clearly displayed before confirmation.

**Escrow Details:**

- Expected hold: 1–4 weeks for district approval + 14-day confirmation window = 3–6 weeks typical
- All escrow funding requires SMS 2FA
- Platform fee (listing fee to seller) and NET amount clearly displayed to seller during listing creation and in listing management portal
- Buyer sees listed price; payment processing fees (CC convenience fee, wire fee) shown separately and added on top
- All fees configurable via `PlatformSetting` — supports adding future fee types (e.g., district water transfer fee) without code changes
- Credit card convenience fee (if applicable) shown separately from listed price

**Refund Flow:**

- **ACH buyers:** Bank account already on file — refund processed automatically via ACH
- **Wire buyers:** Must link a bank account via Stripe Financial Connections before refund can be processed. Wire fees are non-refundable per Terms of Service.
- **Credit card buyers:** Refund to original card — no bank linking needed. Convenience fee refunded on platform-initiated cancellations (district rejection, dispute upheld); non-refundable on buyer-initiated cancellations.

**Chargeback Protection:** Credit card payments carry chargeback risk. The $25K cap limits per-deal exposure. Chargebacks flag the transaction immediately and freeze escrow if not yet released. Admin investigates and coordinates with Stripe.

**Refund Triggers:**

- District rejects the transfer → full refund (method depends on original payment)
- Seller cancels before bidding starts (if escrow pre-funded) → full refund
- Dispute upheld during delivery confirmation → escrow refunded to buyer

**Dispute Resolution:** During the 14-day delivery confirmation window, the buyer can flag an issue (water not appearing in their account, volume discrepancy, etc.). Escrow is held. Admin investigates and coordinates with the district. Resolution options: release to seller, refund to buyer, or negotiated split.

### 3.7 Contracts & Documents

**Overview:** Each completed deal generates four documents: a Legal Agreement (bill of sale), the district's official transfer form, an Agent Authorization Form, and a Transaction Receipt. The first three are generated as PDFs when escrow is funded and sent to DocuSign as a multi-document envelope for e-signature. The Transaction Receipt is generated when the transaction completes and is not signed.

**Document Stack Per Transaction:**

1. **Legal Agreement** — the legal bill of sale between buyer and seller, with WaterTrader.com as agent. Covers price, payment terms, platform fee, escrow conditions, and dispute resolution. Can reference parties by district account number / anonymized identifiers (no names required in this document). Signed via DocuSign.

2. **District Transfer Form (e.g., WWD 554)** — official district paperwork auto-generated by the platform. Pre-filled with: Transferor name and account number (from seller's district account), Transferee name and account number (from buyer's district account), volume, water year, water type. Includes both party names (required by district). Signed by both parties via DocuSign. Submitted to the district by WaterTrader.com on behalf of both parties.

3. **Agent Authorization Form** — authorizes WaterTrader.com to act as the authorized agent for both parties in this transaction with the district. Signed by both buyer and seller via DocuSign. The signed form is submitted to the district along with the district transfer form.

4. **Transaction Receipt** — issued when the transaction reaches Sold status (after delivery confirmation or 14-day auto-release). Summarizes the deal: parties, volume, price, fees (seller's platform fee, buyer's processing fees), net amount to seller, payment method, key dates. PDF stored on S3 and delivered via email. Not signed via DocuSign.

**District Form Auto-Generation:** When escrow is funded, the platform automatically generates the district's official transfer form with all fields pre-filled from listing and transaction data. Each launch district requires its own form template — the admin configures these in the system.

**DocuSign E-Signature Workflow:**

1. Escrow funded → three documents generated as PDFs (BullMQ background job) and uploaded to S3
2. All three PDFs sent to DocuSign as a single multi-document envelope
3. DocuSign delivers signing request to buyer first (routing order 1)
4. Buyer signs all three documents via DocuSign's signing UI
5. DocuSign delivers signing request to seller (routing order 2)
6. Seller signs all three documents
7. DocuSign Connect webhook notifies platform of envelope completion
8. Platform downloads signed copies from DocuSign and stores on S3 (encrypted, pre-signed URL access)
9. Signed district transfer form + signed Agent Authorization Form submitted to district
10. When transaction reaches Sold status → Transaction Receipt generated and delivered to both parties

DocuSign handles signing reminders automatically (configurable in envelope definition). DocuSign's audit trail provides legally binding proof of signing (signer identity, IP, timestamp, authentication).

**DocuSign Authentication:** Server-to-server via JWT Grant with RSA key pair. No user consent redirect required after initial grant. Tokens cached and auto-refreshed.

**Flexibility:** The backend supports a variable number of documents per transaction (one-to-many `TransactionDocument` entity). Additional documents (supplemental forms, etc.) can be added without code changes.

### 3.8 Real-Time Updates (Socket.IO)

**Overview:** Socket.IO infrastructure provides real-time auction and transaction updates. There is no peer-to-peer communication — all events are server-to-client broadcasts. No messaging or chat functionality exists on the platform.

**Event Types:**

- `bid_update` — new bid placed, push updated current high bid to all watchers
- `outbid` — user outbid, push instant notification to their session
- `timer_update` — auction countdown synced across all viewers; snipe extension triggers update
- `escrow_deadline` — real-time 48-hour funding countdown for auction winners
- `listing_status_change` — push updates when listing status changes (goes live, moves to Under Contract, etc.)

Users subscribe to channels based on listings they are watching or bidding on.

### 3.9 Notifications

**Overview:** Multi-channel notification system with tiered importance. SMS is a core MVP feature — every user's phone is verified at registration.

**Channels:**

| Channel | Technology | Use |
|---------|-----------|-----|
| Email | @nestjs-modules/mailer + EJS | All notification types |
| In-App | Notification center (bell icon + unread count) | All notification types |
| SMS | AWS SNS | Transaction alerts, 2FA codes, marketplace alerts |

**Mandatory Transaction Alerts (Cannot Be Disabled)** — sent via both SMS and email:

- You won the auction — fund escrow within 48 hours
- Your escrow has been funded — transfer submitted to district
- District approved your transfer — 14-day delivery confirmation started
- District rejected the transfer — refund initiated
- Your payout has been processed
- Your listing has been approved and is now live
- Your listing was rejected by the district (with reason)
- 2FA verification codes
- Account security alerts (new device login, bank account change)

**Marketplace Alerts (User-Configurable)** — SMS, email, or both:

- New listing in your district
- Auction ending soon
- You've been outbid
- Saved search match — new listing matches alert criteria
- Price change on a watchlisted listing

**Saved Search Alerts:** When a listing transitions to Published status, a background job checks all saved searches for matching criteria and dispatches notifications. Delivery via SMS, email, or both (user's choice).

### 3.10 Admin Dashboard

**Overview:** Comprehensive admin interface for platform oversight. All district data is admin-curated — this is the primary admin workflow.

**Modules:**

- **User Management:** View/search/filter users, manage accounts, view district account verification status, manage Stripe Connect status
- **District Configuration:** Add/edit/manage districts with all entity fields. Configure water types per district (add, edit, reorder, deactivate). Manage district contacts, transfer policies, board meeting schedules, and form templates.
- **District Account Verification Queue:** View all pending, approved, and rejected district account verifications. Admin approves accounts directly (primary path) or optionally triggers district verification email (secondary path). Record phone follow-up notes.
- **Custom Water Type Review Queue:** When sellers select "Other — specify," custom water types are flagged here. Admin reviews and adds legitimate entries to the district's dropdown.
- **Listing Management:** View all listings across all statuses. Override listing status when needed. View district verification status and follow up on stalled verifications. Flag/remove listings with anonymity violations.
- **Transaction Management:** View all active and completed transactions. Monitor escrow status, district transfer progress, delivery confirmation windows. Handle 48-hour funding window expirations.
- **Transfer Form Tracking:** Track all district transfer forms — generated, sent for signature, signed, submitted to district, district response received.
- **Dispute Resolution:** View active disputes, investigation notes, resolution history. Escrow hold/release controls.
- **Payment Dashboard:** Treasury balance, escrow held, payouts processed, refunds, revenue from fees.
- **Platform Analytics:** Transaction volume, GMV (gross merchandise value), platform fees earned, active users, listings by district, average price per AF by district and water year, conversion rates (listing to sale), auction metrics.
- **Audit Logs:** Searchable log of all system actions (who, what, when, IP), exportable as CSV. Identity access logs (who viewed whose identity and when).
- **Platform Settings (`PlatformSetting`):** Runtime-configurable admin settings stored in database — listing verification mode toggle (Mode A/B), all fee configurations (platform fee %, CC fees, cancellation fee), approval token expiry, reminder intervals, settlement delay, auction settings, 2FA thresholds. Managed via a dedicated settings panel.
- **Cancellation Fee Tracking:** View all cancellation fee charges (successful, failed, pending). Failed charges generate admin alerts.

### 3.11 Compliance & Audit Trail

**Overview:** Full audit logging, data retention, encryption, anonymity enforcement, and compliance reporting.

**Audit Trail:** Every significant action logged (user actions, transaction events, admin operations, district responses) with timestamp, actor, action, resource, IP, and metadata. Logs are append-only and cannot be modified.

**Anonymity Enforcement Audit:**

- Log all instances where identity information is accessed
- Track which admin/system process accessed buyer/seller identity for a specific transaction
- Separate audit category for identity access
- API responses strip identity fields by default; identity only included when caller has explicit permission (admin endpoints, district-facing endpoints)
- Listing description content scanning results logged

**Data Retention:** Configurable retention periods per data type. Logs archived to S3 after active retention period. Automated archival via scheduled background jobs.

**Encryption:** Data at rest (RDS encryption, S3 SSE), data in transit (TLS/HTTPS, WSS for WebSockets). Sensitive fields redacted from logs.

**Compliance Reporting:** Transaction history by district, approval audit trails, payment reconciliation, user activity reports, identity access reports. All exportable as CSV.

### 3.12 Security & Two-Factor Authentication

**2FA Framework:** Given transaction sizes of $50,000 to $500,000+, the platform uses tiered 2FA. Primary method: SMS codes (every user's phone verified at registration). Authenticator app offered as optional alternative.

**Actions That Always Require 2FA:**

| Action | Rationale |
|--------|-----------|
| Fund escrow / commit payment | Prevent unauthorized fund movement from stolen sessions |
| Change payout bank account | Primary account takeover target. Also requires email confirmation + 24-hour delay. |
| Cancel listing with active bids | Prevent sabotage from compromised accounts |
| Add new district account | Prevent fraudulent accounts on compromised profiles |
| Place bid over $50K total value | Bids are binding. Threshold configurable by admin. |
| Buy Now over $50K total value | Immediate purchase commitment. Same threshold. |

**Lighter 2FA:** Bids/purchases under $50K require 2FA on first action per session only.

**Optional 2FA:** Login (user preference, not forced). Viewing sensitive account info (user preference).

**Session Security:**

- Idle timeout: 30 minutes (configurable). Browsing remains; transaction actions require re-auth.
- IP/device change alerts via SMS and email
- JWT short-lived access tokens with refresh tokens
- Account lockout after repeated failed logins (configurable, default: 5)
- Password reset invalidates all existing sessions

**API Anonymity Enforcement:**

- Every endpoint returning listing or bid data audited — counterparty identity never included
- Admin and district-facing endpoints are the only places both identities appear together
- Access to identity data logged in audit trail

**Document Security:**

- All documents on S3 with server-side encryption
- Access via pre-signed URLs with expiration
- Documents visible only to uploader, admins, and relevant district official

---

## 4. Technical Architecture

### Tech Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| Backend Framework | NestJS 11 (TypeScript) | REST API, business logic, background jobs |
| Database | PostgreSQL (via TypeORM) | Primary data store, migrations, entities |
| Cache & Queues | Redis + BullMQ | Caching, rate limiting, background jobs, 2FA OTP storage |
| Payments | Stripe Connect + Stripe Treasury + Financial Connections | Seller accounts, escrow, payouts, refund bank linking, credit card (≤$25K) |
| E-Signatures | DocuSign eSignature API | Multi-document envelopes, JWT Grant auth, Connect webhooks |
| Real-Time | Socket.IO | Auction bid updates, outbid alerts, timer sync |
| File Storage | AWS S3 | Documents, contracts, uploads (SSE encrypted) |
| Email | @nestjs-modules/mailer + EJS | Transactional email templates |
| SMS | AWS SNS | 2FA codes, transaction alerts, marketplace alerts |
| Compute | AWS ECS Fargate | Containerized application hosting |
| Database Hosting | AWS RDS | Managed PostgreSQL |
| Cache Hosting | AWS ElastiCache | Managed Redis |
| Monitoring | AWS CloudWatch | Logs, metrics, alarms |
| CI/CD | GitHub Actions | Automated lint, test, build, deploy |

### Infrastructure Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                        AWS Cloud                                │
│                                                                 │
│  ┌──────────────┐     ┌──────────────┐     ┌──────────────┐     │
│  │ ECS Fargate  │────▶│  RDS         │     │  S3          │     │
│  │ (NestJS App) │     │  (PostgreSQL)│     │  (Documents) │     │
│  └──────┬───────┘     └──────────────┘     └──────────────┘     │
│         │                                                       │
│         ├──────────────┐                                        │
│         ▼              ▼                                        │
│  ┌──────────────┐  ┌──────────────┐                             │
│  │ ElastiCache  │  │ CloudWatch   │                             │
│  │ (Redis)      │  │ (Monitoring) │                             │
│  └──────────────┘  └──────────────┘                             │
│                                                                 │
│  ┌──────────────┐                                               │
│  │ SNS          │                                               │
│  │ (SMS + 2FA)  │                                               │
│  └──────────────┘                                               │
└─────────────────────────────────────────────────────────────────┘

External Services:
  ┌──────────────┐
  │ Stripe       │
  │ Connect +    │
  │ Treasury     │
  └──────────────┘
```

### Environments

| Environment | Purpose | Infrastructure |
|-------------|---------|---------------|
| Development | Local development | Local PostgreSQL, Redis |
| Staging | Pre-production testing | Separate AWS resources mirroring production |
| Production | Live platform | Full AWS infrastructure with monitoring and alerting |

### Security

- TLS/HTTPS on all endpoints, WSS for WebSockets
- RDS encryption at rest, S3 server-side encryption
- Secrets managed via AWS Secrets Manager (staging/production)
- CORS restricted per environment
- Helmet.js HTTP security headers
- Stripe webhook signature verification
- Input validation on all endpoints (class-validator)
- SQL injection prevention via TypeORM parameterized queries
- Redis-based rate limiting on auth, payment, and API endpoints
- API-level anonymity enforcement (middleware strips identity from responses)
- Tiered 2FA for high-value actions
- Listing description PII scanning

---

## 5. Phasing

### Phase 1 — MVP

| Area | Scope |
|------|-------|
| Auth & Users | Registration with phone verification, JWT auth, email verification, 2FA framework (SMS), Stripe Connect seller verification, unified dashboard |
| District Accounts | One-to-many district account management, district account verification workflow |
| Listings | Create/edit listings with auction fields, district verification, anonymous marketplace browse, listing lifecycle management |
| Auction System | Open ascending auction, Buy Now, combined mode, snipe protection, bidding rules, real-time updates |
| Search | District filter + sort only (no full-text search) |
| Saved Search Alerts | Buyer-configured alerts for matching new listings |
| District Management | Admin-curated district configuration, expanded district entity, water types per district |
| Payments | Stripe Treasury escrow, wire/ACH/credit card (≤$25K with buyer convenience fee), 48-hour funding window, 14-day delivery confirmation, dispute resolution, chargeback protection |
| Contracts | PDF generation of Legal Agreement + District Transfer Form + Agent Authorization Form + Transaction Receipt, DocuSign e-signatures (multi-document envelopes), S3 storage |
| Real-Time | Socket.IO auction updates (bids, outbid, timers, status changes) |
| Notifications | Email + in-app + SMS (AWS SNS), mandatory + configurable tiers, saved search alerts |
| Admin | User/listing/transaction management, district configuration, verification queues, dispute resolution, analytics, audit logs |
| Compliance | Full audit trail, anonymity enforcement logging, data retention, encryption |
| Infrastructure | AWS (ECS Fargate, RDS, S3, ElastiCache, CloudWatch, SNS), GitHub Actions CI/CD |

### Phase 2 — Enhancements

| Area | Scope |
|------|-------|
| Intermediary Model | WaterTrader.com holding district accounts for complete anonymity (pending legal review) |
| Inter-District Transfers | BOR/DWR approval layer for cross-district transactions |
| District Portal | Dedicated web dashboard for district officials with login, approval management, history |
| Groundwater Credits | Trading within GSAs |
| Split Payment | 50/50 payment mode for large deals |
| Full-Text Search | MeiliSearch integration with typo tolerance, autocomplete, advanced filters |
| Advanced Analytics | Market reports, pricing transparency tools, trend analysis |
| Geographic Search | Map-based search and browsing |
| Mobile Application | Native mobile app |

---

## 6. Appendix

### Platform Role

WaterTrader.com acts as the authorized agent for both buyer and seller. The platform handles escrow, generates paperwork, and submits transfer requests to the district on behalf of both parties. WaterTrader.com does NOT take title to the water — the transfer on the district's books is directly from seller to buyer. This is an agent model, not an intermediary model.

### Anonymity Framework

Anonymity is a transaction-phase firewall. Its purpose is to protect competitive bidding so the market sets the price, not relationships. Total permanent anonymity is not possible — district transfer forms include both party names. But anonymity holds through the auction and price-setting phase.

- **Enforced at:** Platform UI, API endpoints, bank statements, auction bidding, marketplace listings, listing descriptions, audit logs (access tracking).
- **Naturally breaks down at:** District transfer forms (legal necessity), district internal records, post-close word of mouth.

### Glossary

| Term | Definition |
|------|-----------|
| Acre-Foot (AF) | Unit of water volume (~325,851 gallons). Standard unit for water trading. |
| Agent | WaterTrader.com's role — authorized agent for both parties, handling paperwork and escrow, but does NOT take title to the water. |
| Allocation | The amount of water a district assigns to a grower under their contract for a given water year. This is what is traded — not permanent water rights. |
| Auction (Open Ascending) | eBay-style bidding where each bid must exceed the current high bid. Highest bidder wins at auction close. |
| Buy Now | Fixed-price purchase option. First qualified buyer who commits wins immediately. |
| Convenience Fee | Additional processing fee charged to the buyer for credit card payments (2.9% + $0.30, configurable). Not applicable to wire or ACH. |
| CVP | Central Valley Project. Federal water project operated by the Bureau of Reclamation. |
| Delivery Confirmation | 14-day window after district approval where buyer confirms receipt of water before escrow releases. |
| DocuSign Envelope | A container for one or more documents sent for e-signature via DocuSign. Each transaction creates one envelope with the Legal Agreement, District Transfer Form, and Agent Authorization Form (3 signed documents). |
| District | A water district, irrigation district, or similar authority that manages water allocations and must process transfers. |
| District Account | A grower's account within a specific water district, identified by account number and legal entity name. |
| Escrow | Funds held by the platform (via Stripe Treasury) until district approval and delivery confirmation. |
| Intra-District Transfer | A water transfer between two growers within the same water district. Approved solely by the district. |
| Listing Verification | District check confirming the seller has the claimed water available for transfer. |
| Reserve Price | Hidden minimum price in an auction. If not met, auction ends without a sale. |
| Routing Order | DocuSign concept defining the sequence in which signers receive documents. Buyer signs first (order 1), seller second (order 2). |
| Saved Search Alert | Buyer-configured criteria that trigger notifications when matching listings go live. |
| Snipe Protection | Automatic auction time extension when a bid is placed in the final minutes. |
| Stripe Connect | Stripe's platform for managing seller accounts and payouts. |
| Stripe Treasury | Stripe's financial infrastructure for holding and moving funds (escrow). |
| Stripe Financial Connections | Stripe's bank account linking service for ACH refunds. |
| SWP | State Water Project. California state project operated by the Department of Water Resources. |
| Transferee | The buyer/recipient of water in a transfer. Appears on district forms. |
| Transferor | The seller/source of water in a transfer. Appears on district forms. |
| Water Allocation | The amount of water assigned to a grower for a water year. The product traded on WaterTrader.com. |
| Water Type | The specific category of water being transferred (e.g., CVP Ag Contract Supply). Admin-curated per district. |
| Water Year | October 1 through September 30. Allocations and transfers are tied to a specific water year. |
| WWD 554 | Westlands Water District's official intra-district water transfer form. Template for auto-generation. |
| BullMQ | Node.js background job processing library backed by Redis. |

### Requirement Summary

| Module | File | Scope |
|--------|------|-------|
| Project Overview | 00-project-overview.md | Vision, roles, transaction flow, tech stack, phasing |
| Authentication & Authorization | 01-authentication-authorization.md | Registration, login, JWT, 2FA, Stripe Connect, RBAC |
| User Management | 02-user-management.md | Profiles, district accounts, unified dashboard, settings |
| Listings & Marketplace | 03-listings-marketplace.md | Listing creation, auction system, marketplace, anonymity, lifecycle |
| District Approvals | 04-district-approvals.md | District entity, water types, account verification, transfer processing |
| Payments & Escrow | 05-payments-escrow.md | Stripe, escrow, 48-hour funding, delivery confirmation, disputes, refunds |
| Contracts & Documents | 06-contracts-documents.md | Legal Agreement, District Transfer Form, Agent Authorization Form, Transaction Receipt, PDF generation, DocuSign e-signatures |
| Notifications | 08-notifications.md | Email, in-app, SMS, mandatory/configurable tiers, saved search alerts |
| Admin Dashboard | 09-admin-dashboard.md | District config, verification queues, transactions, disputes, analytics |
| Search | 10-search.md | District filter, sorting, saved searches |
| Compliance & Audit | 11-compliance-audit.md | Audit trails, anonymity enforcement, data retention, encryption |
| Infrastructure & Security | 12-infrastructure-security.md | AWS, 2FA infrastructure, API anonymity, WebSocket security, CI/CD |

---

*Document generated for WaterTrader.com — Agricultural Water Allocation Marketplace*
*Last updated: 2026-04-09*
*Based on: WaterTrader-Spec-Review-v2 (James Mathisrud, Cerres Real Estate Advisors, April 6, 2026)*
