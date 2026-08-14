# Tiwi Hub

**A multi-tenant ISP hotspot billing SaaS, built solo from scratch and running in production.**

🌐 [tiwihub.com](https://tiwihub.com) · 📺 [YouTube: @elkdev72](https://youtube.com/@elkdev72)

> ⚠️ This repository is private — Tiwi Hub is an active commercial product. This showcase README documents the architecture, engineering decisions, and problem it solves. Read-only repo access or a live code walkthrough is available on request.

---

## The Problem

Small hotspot operators in Kenya — hostels, apartment blocks, busy streets — want to monetize WiFi access (Starlink Mini + a MikroTik router) but have no affordable way to bill per session. Existing ISP billing platforms are built for large telcos, not a single router in a hostel lobby. Tiwi Hub fills that gap: pay-per-session hotspot billing via M-Pesa or pre-printed cash vouchers, deployable per-site, and manageable from one multi-tenant dashboard.

## What It Does

- **Pay-per-session billing** — customers connect, pay via M-Pesa STK Push (or redeem a printed voucher), and get timed internet access automatically.
- **Multi-tenant SaaS** — each hotspot operator ("Organisation") manages their own sites, pricing, and vouchers independently.
- **Zero manual intervention** — MikroTik routers authenticate every session against FreeRADIUS in real time; Django never talks to the router directly.
- **Automatic expiry** — Celery Beat sweeps expired sessions and revokes access without operator involvement.
- **Revenue leakage defense** — active mitigation against MAC spoofing, DNS tunneling, and TTL-based tethering bypass on the captive portal.

## Architecture

```
┌─────────────┐        RADIUS (UDP 1812/1813)       ┌──────────────┐
│  MikroTik    │ ───────────────────────────────────▶│  FreeRADIUS   │
│  Hotspot AP  │◀─────────────────────────────────── │  + PostgreSQL │
└─────────────┘         Access-Accept/Reject          └──────┬───────┘
                                                               │
                                                        radcheck / radusergroup
                                                               │
┌─────────────┐        M-Pesa STK Push callback      ┌────────▼───────┐
│   Customer   │ ────────────────────────────────────▶│    Django      │
│   (phone)    │                                       │  (app logic)   │
└─────────────┘                                       └────────┬───────┘
                                                               │
                                                        Celery Beat (expiry)
                                                               │
                                                        ┌───────▼───────┐
                                                        │     Redis      │
                                                        └────────────────┘
```

**Key design principle:** Django never calls the MikroTik RouterOS API directly. The router pulls authentication and session policy from FreeRADIUS over standard RADIUS protocol (UDP). Django's only job is writing session state into `radcheck`/`radusergroup` on successful payment and cleaning up on expiry — this keeps the billing logic decoupled from any single router vendor or firmware version.

**Two-layer expiry** — Session-Timeout is enforced at the MikroTik level *and* backed up by a Celery task deleting the `radcheck` entry, so a session can't outlive its paid window even if the router misses the signal.

## Stack

| Layer | Technology |
|---|---|
| Backend | Django, Django REST Framework |
| Auth/Billing DB | FreeRADIUS 3.2.5 + PostgreSQL |
| Async tasks | Celery + Celery Beat + Redis |
| Payments | M-Pesa Daraja API (STK Push) |
| Network hardware | MikroTik RouterOS (hAP / RB941), Starlink Mini |
| Frontend | `app.tiwihub.com` (host-branched: dashboard + marketing) |
| Hosting | DigitalOcean VPS (RADIUS/DB layer) + Render (app layer) |
| Backups | Automated pg_dump → Supabase, cron-scheduled |

## Engineering Highlights

- **Dynamic RADIUS client resolution** — moved off a bulk-config, cron-restart workaround to a virtual server using live SQL xlat queries against the `nas` table, so new sites can be provisioned without restarting the RADIUS service.
- **Handling unreliable WAN IPs** — Starlink's IP rotation was breaking NAS client matching; solved with a Django heartbeat endpoint that upserts the `nas` table keyed on a stable site identifier rather than a volatile IP.
- **Captive portal Android compatibility** — Transsion/Tecno (Unisoc) devices use a non-standard connectivity-check endpoint; solved by serving a matching `generate_204` responder rather than relying on router-embedded static file handling.
- **Zero-downtime infra migration** — migrated the full production stack (Postgres, FreeRADIUS, Redis, Celery) from Azure to a DigitalOcean droplet with a documented, repeatable runbook and no data loss.
- **Security hardening** — UFW-scoped firewall rules, fail2ban, ZAP-scanned and remediated cookie/header configuration (HttpOnly, Secure, HSTS, CSP), MikroTik Winbox/API access restricted to gateway IP only.

## Status

Live in production across multiple sites, processing real M-Pesa payments and voucher redemptions. Actively documented in a public build log on [YouTube](https://youtube.com/@elkdev72).

## Get in Touch

Repo access, commercial licensing inquiries, or technical walkthroughs: reach out via [tiwihub.com](https://tiwihub.com) or GitHub DM [@elkdev72](https://github.com/elkdev72).
