# ClubHub Mobile — Android (Kotlin + Jetpack Compose)

> **SIG ESTIN · Module Mobile** — Native Android companion app for **ClubHub** (*Gestion des clubs et des activités*), consuming the ClubHub Django REST API (`/api/v1/`).

![Platform](https://img.shields.io/badge/Platform-Android%20(minSdk%2026%20|%20targetSdk%2036)-15803D)
![Language](https://img.shields.io/badge/Language-Kotlin%202.1+-6D28D9)
![UI](https://img.shields.io/badge/UI-Jetpack%20Compose%20%2B%20Material%203-0062E0)
![Figma](https://img.shields.io/badge/Figma-41%20Screens%20%2B%2012%20Wireframes-0B1220)

---

## Quick Links

| Resource | Link |
|---|---|
| **Figma Design & Interactive Prototype** | [**ClubHub Mobile — Wireframes & UI (Kotlin Android)**](https://www.figma.com/design/L2z5ab5Xzm7IBbbj5Ksoxy) *(7 pages · 41 High-Fi screens · 12 Wireframes · 5 clickable flows)* |
| **Interactive Browser Prototype** | [`docs/mobile-ui-preview.html`](docs/mobile-ui-preview.html) *(open locally in any browser — toggle High-Fi ↔ Wireframe across all 41 screens)* |
| **Architecture, Stack & Team Tasks** | [`docs/MOBILE-ARCHITECTURE-AND-PLAN.md`](docs/MOBILE-ARCHITECTURE-AND-PLAN.md) |
| **UI System, Audit & Figma Node Index** | [`docs/MOBILE-UI-AND-WIREFRAMES.md`](docs/MOBILE-UI-AND-WIREFRAMES.md) |
| **Backend REST API Contract** | [`docs/API-CONTRACT.md`](docs/API-CONTRACT.md) |
| **Survey Findings (`n = 42`) & `US-36` Team Finder** | [`docs/SURVEY-AND-BACKLOG-NOTES.md`](docs/SURVEY-AND-BACKLOG-NOTES.md) |
| **Contributing Guide** | [`CONTRIBUTING.md`](CONTRIBUTING.md) |

---

## What's Inside This Repo

- **Full 41-screen mobile UX/UI** matching all **32 web ClubHub screens** + **3 new `Team Finder` screens (`US-36`)** requested in the ESTIN student survey (`n = 42`) + **6 mobile lifecycle, modal & system-state screens (`S-36`–`S-41`)**:
  - **Auth (3):** Sign In (`S-01`), Accept/Decline Club Invite (`S-02`), Reset Password (`S-03`)
  - **Student (8):** Discover (`S-04`), Activity Detail (`S-05`), Calendar (`S-06`), Clubs Directory (`S-07`), Club Public Page (`S-08`), My Space (`S-09`), Offline QR Ticket (`S-10`), Settings & Alerts (`S-11`)
  - **Team Finder — NEW (`US-36`, 3):** Team Finder Board (`S-33`), Post Solo/Team Listing (`S-34`), My Team & Incoming Requests (`S-35`)
  - **Club Admin (9):** Overview (`S-12`), Activities (`S-13`), 4-Step Wizard + HTTP 409 Room Conflict (`S-14`), Manage Activity (`S-15`), **Dark-Mode CameraX QR Door Scanner (`S-16`)**, Members & Invites (`S-17`), Club Approvals & Resubmit (`S-18`), Reports & CSV (`S-19`), Club Page Editor (`S-20`)
  - **School Reviewer (3):** Inbox w/ Auto-Checks (`S-21`), Room Calendar (`S-22`), Decision History (`S-23`)
  - **Global Admin (9):** Platform Overview (`S-24`), All Clubs (`S-25`), Add Club (`S-26`), Club Governance (`S-27`), Users & Roles (`S-28`), Rooms & Exam Blocks (`S-29`), Read-Only Approvals (`S-30`), Platform Rules (`S-31`), Immutable Audit Log (`S-32`)
  - **Onboarding, Modals & System States — NEW (6):** Splash & Session Routing (`S-36`), Student Register (`S-37`), Notifications Feed (`S-38`), Material 3 Bottom Sheets (`S-39`), CameraX Permission & Scan Errors (`S-40`), Offline / Loading / Empty / Server-Error States (`S-41`)
- **Planned Android Architecture:** Kotlin + Jetpack Compose + Material 3 + Hilt + Retrofit/OkHttp (JWT auto-refresh `Authenticator`) + Room DB (offline QR ticket cache) + CameraX / ML Kit Barcode Scanning + ZXing + WorkManager (24h reminders).

---

## Team & Individual Task Ownership

| Member | Nickname | Role | Mobile Ownership |
|---|---|---|---|
| **HAMOUDI Ahmed Iyad** | Spouki | Product Owner · UX/UI | Figma handoff, SVG → Vector Drawables, `Inter` font bundle, `S-21` Reviewer UI, `US-36` Team Finder spec, Usability Test |
| **BENMERIEM Abdelkader** | Kader | Scrum Master · Lead Android | Gradle/Hilt scaffold, Design System, Retrofit + JWT `TokenAuthenticator`, Auth (`S-01`–`S-03`), Club Admin + CameraX QR Scanner (`S-12`–`S-20`) |
| **BENGADI Massiouane** | Massi | Android UI Dev | Student flows (`S-04`–`S-11`), ZXing QR Ticket, Calendar intent, Team Finder UI (`S-33`–`S-35`) |
| **GOUHMAZ Abdelkader** | Dadi | Lead Backend | Emulator/LAN dev config (`10.0.2.2`), DTO fixtures, concurrent JWT refresh verification, Team Finder endpoints |
| **AZIZI Yahya** | Yehya | Backend (Ops) | Rapid QR check-in/duplicate/undo responses, Reviewer checks, notification idempotency, optional FCM |
| **HIMEUR Haroun** | Haroun | DB · QA · CI/CD | Room DB offline cache, `NetworkMonitor`, WorkManager reminders, GitHub Actions CI, unit/UI tests, signed APK |

---

## Getting Started (Sprint M1 Setup)

1. Install **Android Studio** (bundles JDK 21, Gradle, and Emulator) — `minSdk = 26`, `compileSdk = 36`.
2. Start the ClubHub Django backend locally with `DJANGO_DEBUG=1` and `DJANGO_ALLOWED_HOSTS=localhost,127.0.0.1,10.0.2.2`.
   - From **Android Emulator:** API base URL is `http://10.0.2.2:8000/api/v1/`
   - From **Physical Android Phone (USB):** run `adb reverse tcp:8000 tcp:8000` and use `http://127.0.0.1:8000/api/v1/`
3. Never commit `local.properties`, keystores (`*.jks`), or tokens (already covered by `.gitignore`).

---

## License & Academic Context

Built for the **Master — Mobile & Scrum Modules (SIG ESTIN)**, École Supérieure en Sciences et Technologies de l'Informatique et du Numérique (ESTIN Béjaïa), 2026.
