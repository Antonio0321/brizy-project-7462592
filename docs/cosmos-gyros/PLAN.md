# Cosmos Gyros — Ordering System Plan (draft v1, 2026-12-05)

Status: **draft, partly decided** (see "Decisions made" + "Decisions needed").

## Decisions made
- 2026-12-05: **Cash on delivery only** at launch (no online card payment).
- 2026-12-05: Online orders are **fiscalized at delivery** (when driver marks "Delivered").
- 2026-12-05: **Own drivers** for our own online orders. **Also on Wolt** (Wolt couriers, Wolt iPad).

### Wolt (proposal)
- Wolt orders are still **our sales → must be fiscalized by us** (confirm with accountant: when + buyer).
- **Launch (phase 1):** Wolt iPad stays. Cashier has a **"Wolt" button** in POS → re-enter order fast (or Wolt order no.) → fiscal receipt + kitchen ticket. Wolt sales reported separately.
- **Target (phase 2, if Wolt approves):** direct **Wolt API integration** (Order/Menu/Venue API, free, needs Wolt approval via account manager) → Wolt orders land automatically in POS + kitchen printer, menu & sold-out synced from our system, iPad optional.
- Wolt API facts (developer.wolt.com, checked 2026-12-05): free; needs signed T&C + approval (Wolt can refuse); OAuth2/JWT; **webhook → we pull order** (`GET /v2/orders/{id}`), then accept / reject / ready / delivered; supports **self-delivery** orders (`/self-delivery/accept`, `/delivered`, tracking location) → our drivers could deliver Wolt orders too; Menu API rate limit **1 request / 15 min per venue**; test venue given by Wolt before go-live (pilot venue).
- Status 2026-12-05: client has **no Wolt contract yet**. Decision: build the Wolt integration **ready in advance**.
  - Build a `WoltAdapter` against the public docs + a **local Wolt simulator** (fake webhooks + sample order payloads from docs) so the full flow is tested without credentials.
  - Real test credentials only come **after contract + signed T&C** (Wolt creates test venue) → expect 1–2+ weeks extra before go-live.
- Action now: ask Wolt account manager / developer.wolt.com form for integration access (approval takes time).
- Fallback if refused: certified middleware partner from Wolt's catalog, or stay on manual "Wolt" button.

### How "fiscalize at delivery" will work (proposal)
- One dedicated **"Delivery" fiscal device (TCR)** for the shop; the server fiscalizes (cloud), not the driver's phone → works even if driver has weak signal.
- Driver taps **Delivered + Cash received** → server issues cash invoice → customer gets the invoice by **email** (if account) and an **SMS/link with QR** (no account). Online-shop exception = no paper print required (confirm with accountant).
- **Driver cash**: each driver gets a cash balance; end-of-shift handover to cashier is recorded (cash in on the delivery TCR).
- Order refused at the door → no invoice issued, order marked "Failed", no fiscal cancel needed.

## 1. What we build (scope as described by the client)

| # | Module | Who uses it | Device |
|---|--------|-------------|--------|
| 1 | **POS (cashier)** | Cashier | Windows PC, touch screen **or** mouse (both layouts) |
| 2 | **Fiscalization** | System | Via fiscal provider API (Daisy first, e-bills fallback) |
| 3 | **Printing** | System | 2× 80 mm thermal printers: cashier (fiscal receipt) + kitchen (order ticket) |
| 4 | **Online order board** | Staff | PC or tablet — accept / preparing / ready / out for delivery / delivered (Wolt-style) |
| 5 | **Customer order tracking** | Customer | Web page with live status |
| 6 | **Driver app** | Drivers (own accounts) | Phone — update status; GPS tracking later |
| 7 | **Auto fiscal invoice on delivery** | System | Fiscalized when delivered; emailed if customer has account, else "random client" |
| 8 | **Website** | Public | WordPress, connected to our system via API (menu + orders) |

## 2. Research findings (fiscalization, Albania)

- **Law 87/2019** — clearance model: every invoice goes to the tax authority (CIS) at issue time, gets **NIVF** back; software generates **NSLF**. **QR code mandatory** on every receipt.
- **Daisy & ETM** → their software is **FaturON** (DPT/AKSHI certified). They *have* APIs (confirmed in their own 2026 job post) but **docs are not public** → we must request API docs + sandbox from them (+355 68 402 2529, info@daisy-etm.com).
- **"e-bills"** → most likely **Bills.al** (BNT Electronics). Has **cloud + on-premises API**; on-prem works **offline** and re-fiscalizes later. Needs confirmation.
- Other providers with **public, well-documented REST APIs** (good benchmark / plan C): **easyPos** (public OpenAPI, sandbox, idempotent `docId`), **fature.al**, **IVA FiscAPI**.
- Rules that shape the software:
  - **Card payment = cash invoice** (must be printed at POS).
  - **Daily opening cash deposit** per device (TCR) **before the first cash invoice** (can be 0.00); cash in/out during the day must be registered.
  - **Offline**: issue + print without NIVF, must fiscalize within **48 h**.
  - **Online-shop orders**: invoice does **not** have to be printed → can be **emailed** (fits our delivery flow).
  - Cancellations = new fiscal document (cancel/corrective), never delete.
  - Timeouts: re-check status with same document id before retrying (avoid double fiscalization).

## 3. Recommended architecture (my proposal — open to debate)

**One cloud backend + one shared web front-end, packaged per device.** Not separate apps per device.

- **Backend**: TypeScript (Node, NestJS or Fastify) + **PostgreSQL** + **WebSockets** for live order updates. Hosted in EU (Hetzner/DigitalOcean).
- **POS on Windows**: same React app wrapped in **Tauri** (light desktop shell) → gives silent printing to 80 mm ESC/POS printers, local **offline queue (SQLite)**, auto-update, kiosk/fullscreen. Touch + mouse = responsive layout, large buttons, keyboard shortcuts.
- **Order board** (tablet/PC) + **driver app**: **PWA** first (installable from browser, no app store). For **GPS tracking** later → native app (React Native/Expo), because browsers can't track location reliably in background.
- **Fiscal layer**: `FiscalProvider` interface → `DaisyProvider`, `BillsProvider` (and others) — switch provider by config, no rewrite.
- **Printing**: ESC/POS over **LAN (Ethernet) printers** recommended (not USB) → kitchen printer can sit anywhere; online orders can also auto-print in kitchen.
- **WordPress**: WP stays the marketing site. Ordering = our app embedded (e.g. `order.cosmosgyros.al` or a small WP plugin that loads menu from our API). **Menu lives in ONE place: our system.** Do NOT build ordering in WooCommerce (two menus, two order flows, fiscalization hacks).

## 4. Things not mentioned but needed

1. **Menu management**: categories, items, **modifiers** (sauces, extras, "pa qepë"), combos/menus, sizes, VAT code per item, images, availability on/off (sold out).
2. **Users & roles**: owner, manager, cashier, kitchen, driver — PIN login on POS.
3. **Shifts / cash drawer**: opening deposit (fiscal requirement), cash in/out, end-of-shift report, cash per driver (drivers collect cash!).
4. **Refunds / cancellations / discounts** with fiscal cancel documents + manager approval.
5. **Order types**: dine-in, take-away, delivery, pickup (online). Order **number** on both tickets.
6. **Delivery**: zones + delivery fee + minimum order, ETA, opening hours, **"pause online orders"** button when busy.
7. **Online payment**: decided cash on delivery at launch. Later: local gateway (POK, Paysera, bank e-commerce) — Stripe not available in Albania.
8. **Notifications**: loud sound + auto-print on new online order; customer SMS/WhatsApp/email on status changes.
9. **Customer accounts**: order history, saved addresses, fiscal invoices; **privacy consent** (Albanian data-protection law).
10. **Reports**: sales by day/hour/item/payment type/channel, driver reports, export for accountant.
11. **Optional / later**: kitchen display screen (KDS) instead of paper, customer pickup display ("order 23 ready"), loyalty, multi-branch, inventory/recipes.

## 5. Phases

| Phase | Deliverable | Goal |
|-------|-------------|------|
| **0** | Decisions + fiscal provider sandbox + hardware list | Unblock |
| **1** | Backend, menu admin, **POS (Windows)**, 2-printer flow, **fiscalization**, shifts/cash | Shop can sell at the counter |
| **2** | Online ordering web, order board (tablet), live customer status, WordPress connection, **Wolt API** (if approved) | Online orders |
| **3** | Driver PWA, delivery statuses, **auto-fiscalize on delivery + email invoice**, driver cash | Delivery |
| **4** | GPS tracking (native driver app), reports+, loyalty, extras | Growth |

## 6. Decisions needed from client

1. Fiscal provider: does Cosmos Gyros already have a contract with **Daisy/FaturON**? Who contacts them for **API docs + sandbox**? Is "e-bills" = **Bills.al**?
2. Business data: **NUIS**, **electronic certificate (.p12)**, VAT registered or not, number of cash desks (TCR).
3. Accountant to confirm: delivery invoice may be emailed/SMS (no print) + separate Delivery TCR is OK.
4. Hardware: printers already bought? (recommend LAN ESC/POS 80 mm, e.g. Epson TM-T20III / Xprinter LAN). Cash drawer?
5. Domain + hosting for the WordPress site and the order app.
6. Languages: Albanian only, or + English?
7. Branding files (logo, colors, fonts, menu with prices & photos).
