# Bank ERP Pilot – Clickable Prototype

A front-end prototype of a back-office ERP for a mid-sized Nigerian bank with 8 branches. It's built to walk a client through the product before any backend work starts.

> **This is a prototype, not a working system.** There's no backend, database or authentication. Everything runs in the browser, and the data resets when you reload the page. All names, accounts and figures are fictional sample data.

## Live demo

Open `index.html` in any browser. No build step and no dependencies.

To host it with GitHub Pages: **Settings → Pages → Deploy from branch → `main` / root**.

## Roles

Pick a persona on the entry screen. No password is needed.

| Persona | Role | Scope |
|---|---|---|
| Adaeze Okonkwo | Super Admin, Head of Operations & IT | All branches. Approves requisitions, leave and journals. Runs payroll, manages users, reads the audit trail |
| Tunde Bakare | Branch User, Operations Officer, Ikeja | Own branch only. Raises requisitions, applies for leave, reports asset faults, flags suspicious transactions |

## Modules

1. **Dashboard**: separate views for admin and branch user, with KPIs, pending decisions and regulatory deadlines
2. **Finance & General Ledger**: journal entries (only balanced journals post), budget vs actual, chart of accounts
3. **Procurement**: approval chain that scales with the amount (₦5m / ₦20m thresholds). Above ₦1m, 3 vendor quotes are required
4. **HR & Payroll**: staff directory, payroll run, printable payslips. PAYE follows the Nigeria Tax Act 2025 bands (effective Jan 2026), with 8% / 10% pension and 2.5% NHF
5. **Leave**: working-day counts that exclude weekends and public holidays, balance checks, overlap detection
6. **Fixed Assets**: ATMs, generators, solar, vehicles and IT, with straight-line net book value and fault reporting
7. **Compliance & AML**: CTR thresholds (₦5m individual / ₦10m corporate), STR escalation, and a calendar of regulatory returns (CBN, NFIU, NDIC, NDPC)

Admin also gets **Users & Roles** (with a permission matrix) and a read-only **Audit Trail**.

## Suggested demo flow

1. Enter as **Tunde** and raise a purchase requisition.
2. Click **Switch role** and enter as **Adaeze**.
3. Approve or reject the requisition (a rejection needs a reason).
4. Open **Audit Trail** to see both actions logged.

## Configuration

The client name is set in one line at the top of the script:

```js
const CFG = { bank: 'Bank of Nigeria', short: 'BoN', todayStr: '2026-11-29' };
```

`todayStr` fixes the demo date, so deadline countdowns and leave validation stay consistent.

## Not in scope (needed for production)

- Backend, persistence and real authentication (SSO / staff directory)
- Integration with core banking (e.g. Finacle, T24)
- Hosting, data residency and NDPA 2023 compliance
- Real regulatory filing (e.g. NFIU goAML submission)

## Tech

A single static HTML file with vanilla JavaScript and CSS. No frameworks, no external dependencies.
