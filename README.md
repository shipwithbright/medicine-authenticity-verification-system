# Medicine Authenticity Verification System (MAVS)

A practical serialization and status-tracking solution for detecting counterfeit medicines and blocking packaging reuse.

![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)
![Status: Prototype](https://img.shields.io/badge/Status-MVP%20%2F%20Prototype-orange.svg)

---

## Table of Contents

- [The Problem](#the-problem)
- [The Solution](#the-solution)
- [How It Works](#how-it-works)
- [Inspired by the EU Falsified Medicines Directive](#inspired-by-the-eu-falsified-medicines-directive)
- [Gaps in the European Model and How MAVS Addresses Them](#gaps-in-the-european-model-and-how-mavs-addresses-them)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [License](#license)

---

## The Problem

Counterfeit and substandard medicines remain a serious public-health threat. Barcodes on medicine packs often return no useful information when scanned, especially in markets such as Ghana.

Even when an authentication code works, a critical vulnerability remains: a counterfeiter can obtain **empty genuine packaging**, place fake product inside, and sell it. Static "this pack was produced by a licensed manufacturer" checks do not stop reuse of the physical pack or its code.

As a result, patients and many pharmacy staff lack a reliable, real-time way to confirm both:

1. Whether a pack is authentic, and
2. Whether that specific pack has already been sold.

## The Solution

MAVS combines **pack-level unique identifiers** with a **live sales-status database** under the oversight of the national regulatory authority (FDA or equivalent).

### Core features

- **Unique serialised identifier per pack**, encoded in a 2D Data Matrix barcode and issued only to verified, licensed manufacturers or importers through the standards authority.
- **Decommissioning at point of dispensing.** When a licensed pharmacy or Medicines Control Authority (MCA) outlet dispenses a pack, the pharmacist scans it and marks it as "sold / dispensed" in the central database. That serial can no longer be verified as available.
- **Dual verification access:**
  - **Pharmacist / MCA interface:** full scan, authenticity check, and mandatory decommissioning.
  - **Customer interface:** simple scan (or SMS/USSD fallback) returning a clear status.

### Customer-facing statuses

| Status | Meaning |
|---|---|
| ✅ **Authentic & Available** | Legitimately produced and not yet sold |
| ⚠️ **Authentic but Already Sold** | Legitimate serial, but the pack has already left the supply chain |
| ❌ **Invalid / Unknown** | Serial not recognised |

MAVS therefore answers two questions at once: *"Was this pack legitimately produced?"* and *"Has this specific pack already left the legitimate supply chain?"* This directly closes the empty-pack reuse attack.

## How It Works

```
Manufacturer / Importer          Central Repository             Pharmacy / MCA              Customer
        |                               |                            |                         |
        |-- register serials, issue --->|                            |                         |
        |   Data Matrix per pack        |                            |                         |
        |                               |                            |                         |
        |                               |<-- scan & verify pack -----|                         |
        |                               |--- authentic / available ->|                         |
        |                               |<-- decommission (sold) ----|                         |
        |                               |                            |                         |
        |                               |<------------------ scan / SMS / USSD check ----------|
        |                               |-------- Authentic but Already Sold ----------------->|
```

**Serial-number lifecycle:** `issued → active → decommissioned`

## Inspired by the EU Falsified Medicines Directive

MAVS deliberately follows the proven architecture of the EU Falsified Medicines Directive (FMD) and national systems such as securPharm:

- A unique identifier per pack (product code + randomised serial number + batch + expiry) carried in a 2D Data Matrix.
- A central repository recording the status of every serial number.
- Mandatory verification and decommissioning by the person authorised to supply the medicine to the public.
- Anti-tampering packaging features as a complementary physical safeguard.

MAVS keeps the same core logic (unique serialisation plus a status change on supply) and adapts it for environments with higher counterfeit prevalence, variable connectivity, and a stronger need for direct patient empowerment.

## Gaps in the European Model and How MAVS Addresses Them

| Gap in the EU model | MAVS approach |
|---|---|
| Limited direct consumer verification; patients rely on the pharmacy scan | First-class customer channel (app + SMS/USSD) so the public can check independently |
| Heavy dependence on perfect pharmacy compliance and always-on connectivity | Offline-tolerant design and clear dual interfaces for intermittent internet |
| High cost and complexity of full end-to-end track-and-trace | Start with a focused "point-of-dispensing + public verification" layer that delivers immediate value |
| Less emphasis on public alerts and education in low-literacy settings | Simple status messages and workflow designed for broad accessibility |

MAVS is designed to be complementary to, and compatible with, the national Pharmaceutical Traceability Strategy and GS1 standards.

## Tech Stack

A pragmatic MVP stack that a small team or individual can build and demo, while staying extensible toward national scale.

**Client**
- Mobile: Flutter or React Native (single codebase, good barcode-scanning support)
- Web dashboard (pharmacist and admin): React or Next.js
- SMS/USSD gateway integration for feature-phone users

**Backend**
- Node.js (NestJS) or Python (FastAPI / Django)
- PostgreSQL for serial numbers, status, and audit logs
- Redis for caching and rate limiting
- Auth: JWT with role-based access (pharmacist, regulator, public)

**Core services**
- GS1-compatible Data Matrix generation and validation
- Serial-number lifecycle management
- Audit logging and duplicate-scan detection/alerting
- Optional message queue (RabbitMQ or AWS SQS) for asynchronous status updates

**Infrastructure and DevOps**
- AWS or Google Cloud (or on-premise where regulation requires)
- Docker with basic Kubernetes or ECS
- GitHub Actions for CI/CD
- Logging and Sentry for monitoring

**Additional**
- Secure API for future integration with national TRVST / FDA systems
- Analytics dashboard for duplicate attempts and geographic red flags

## Getting Started

> The project is at an early prototype stage. Update this section as the codebase takes shape.

```bash
# Clone the repository
git clone https://github.com/<your-username>/mavs.git
cd mavs

# Install dependencies (example; adjust to your chosen stack)
# npm install    or    pip install -r requirements.txt

# Configure environment
cp .env.example .env

# Run the development server
# npm run dev    or    uvicorn app.main:app --reload
```

## Roadmap

- [ ] Problem analysis and threat model for packaging reuse
- [ ] System architecture diagrams
- [ ] Serial-number issuance and lifecycle API
- [ ] Pharmacist interface: scan → verify → decommission
- [ ] Customer interface: scan / SMS / USSD status check
- [ ] Audit logging and duplicate-scan alerts
- [ ] Analytics dashboard (duplicate attempts, geographic flags)
- [ ] Short pilot proposal
- [ ] Integration with national TRVST / FDA systems

## Contributing

Contributions, ideas, and feedback are welcome. Please open an issue to discuss significant changes before submitting a pull request.

## License

This project is licensed under the [MIT License](LICENSE). Copyright © 2026 Bright.
