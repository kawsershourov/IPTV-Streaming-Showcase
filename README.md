# SunPlex.live — IPTV Streaming Platform

A complete **PHP/MySQL live-TV streaming web application** built for ISP networks. Streams live HLS channels through the **FWD Ultimate Video Player (v11.0) JS engine**, organised into categories, with user accounts, subscription-based premium access, channel health monitoring, geo/ISP access control, and a full admin panel.

Runs on XAMPP locally, deploys to any cPanel host. Built to survive large match/event traffic spikes.

> **Source code is private.** This repository contains the public README only. For a code review, demo, or commercial licensing, please contact me — details below.

---

## Highlights

### Front-end (viewer)
- **Live HLS player** — FWD Ultimate Video Player v11.0 engine, autoplay, quality/volume/fullscreen controls, channel playlist rail
- **Category grid** — dark IPTV layout (Live Events, Sports, News, Entertainment, Local, Documentary) with logo tiles and LIVE badges
- **Watch page** — switch channels without leaving the page; premium channels gated by subscription
- **Live visitor stats bar** — real-time online/visitor counts with an admin-configurable refresh interval
- **Responsive** — works on mobile, tablet, and desktop

### Accounts & subscriptions
- Registration / login / forgot-password with hardened sessions
- Subscription plans (Free / Premium / VIP) with expiry-based premium gating
- Manual plan assignment from the admin panel

### Admin panel
- **Channels** — full CRUD: stream URL, type (HLS/DASH/MP4/YouTube), category, logo, live/premium flags, sort order
- **Categories, Users, Plans** — full CRUD, with CSV channel import
- **Media library** — drag-and-drop uploads with automatic **WebP optimization** (downscale + re-encode, ~10× smaller) and batched large-upload handling
- **Player studio** — 60+ settings: skins, colors, buttons, playlist position, autoplay, vector icons
- **Settings** — site identity, registration toggle, guest access, subscriptions on/off

### Reliability & access control
- **Channel health checks** — scheduled cron pings each stream, auto-hides dead channels, and emails the admin
- **Geo / ISP access control** — restrict access by country or IP range (built for ISP-only services), with GeoLite2 + live IP-API lookups
- **Visitor analytics** — per-visit logging with ISP name, real external IP detection, and optional data-retention auto-prune
- **SMTP mailer** — transactional + alert email with automatic retry on transient failures

### Performance & scalability
- Cached stats hot-path with early session release (hardened for traffic spikes)
- Automatic image WebP conversion to cut page weight ~88%
- Long-cache static assets, gzip, cache-busted bundles
- Tuned for PHP-FPM + Apache under event-day load

---

## Tech stack

| Layer | Technology |
|---|---|
| Backend | PHP 8.x with PDO (no framework — clean, deployable anywhere) |
| Database | MySQL / MariaDB with InnoDB and performance indexes |
| Player | FWD Ultimate Video Player v11.0 (JS engine, HLS.js) |
| Frontend | Vanilla JS, custom dark IPTV theme (no heavy framework) |
| Geo / IP | MaxMind GeoLite2 (MMDB) + IP-API lookups, cached |
| Server | Apache (XAMPP / cPanel) with mod_rewrite, mod_headers, PHP-FPM |

---

## Use cases

Built for and used by **VISION Technologies Ltd**, Pabna, Bangladesh — an ISP-restricted IPTV service for subscribers.
Adaptable for any business that needs to:
- Stream live HLS TV channels to its own network or subscribers
- Gate premium content behind subscription plans
- Restrict access by ISP / country / IP range
- Monitor stream health and get alerted when a channel goes down
- Handle large concurrent audiences during live matches and events

---

## Security & UX
- CSRF protection with token rotation
- Hardened session handling (httponly, samesite=Lax, secure cookies, idle timeout)
- HSTS, X-Content-Type-Options, X-Frame-Options, Referrer-Policy, clean URLs
- Role-based admin guard
- Toast notifications + custom themed confirm modals
- AJAX live updates (stats, reports) with graceful backoff

---

## Licensing

This is **commercial software**. The source code is licensed per deployment.

If you would like to:
- See a **live demo** of the platform
- **Buy a license** for your ISP / streaming service
- Discuss a **customized version**
- Review the **source code** privately

please contact:

**Kawser Islam Shourov**
Email: kawsershourov7733@gmail.com
GitHub: [@kawsershourov](https://github.com/kawsershourov)

---

## License

Copyright © 2026 Kawser Islam Shourov. All Rights Reserved.

See [LICENSE](LICENSE) for the full proprietary license terms.
