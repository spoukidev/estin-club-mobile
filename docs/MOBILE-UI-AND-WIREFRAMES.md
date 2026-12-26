# ClubHub Mobile (Android · Kotlin) — Full 41-Screen UI System, Audit & Figma Prototype

> **Live Figma Design & Interactive Prototype:** [`ClubHub Mobile — Wireframes & UI (Kotlin Android)`](https://www.figma.com/design/L2z5ab5Xzm7IBbbj5Ksoxy)
>
> **File Key:** `L2z5ab5Xzm7IBbbj5Ksoxy` · **Parity:** **32 / 32 Desktop Screens + 3 Team Finder Screens (`US-36`) + 6 Onboarding, Modal & System-State Screens = 41 Total**
>
> **Clickable Prototype Flows in Figma:** **116+ interactive `ON_CLICK` links** + **5 Flow Starting Points** (click **▶ Present** on Pages 03, 04, 05, 06, or 07).
>
> **Interactive Browser Prototype:** Open [`mobile-ui-preview.html`](mobile-ui-preview.html) in any browser.

---

## 1. Figma File Structure (7 Pages · 100% Editable Vectors)

| Page | Node ID | Screens | Prototype Flow Starting Point | Reactions |
|---|---|---|---|---:|
| `01 · Foundations & Components` | `0:1` | Tokens, `ClubHub Mobile` variables (30), **8 Figma Components** (`BrandLogo "C"`, `OpsBottomNav`, `BottomNav`, Buttons, Chips, `ActivityCard`) | — | — |
| `02 · Low-Fi Wireframes (12 Core Flows)` | `2:2` | `WF-01` → `WF-12` grayscale annotated blueprint | — | — |
| `03 · Auth, Student & Team Finder (14 Screens)` | `2:3` | **`S-01` → `S-11` + `S-33` → `S-35` (`US-36` Team Finder)** | `Student & Auth Full Flow (S-01 → S-11)` (`8:25`) | **38+** |
| `04 · Club Admin UI (9 Screens)` | `2:4` | **`S-12` → `S-20`** (Full Bytecraft OpsShell + Dark CameraX QR) | `Club Admin Flow (S-12 → S-20)` (`8:938`) | **32** |
| `05 · Reviewer UI (3 Screens)` | `7:2` | **`S-21` → `S-23`** (Inbox, Room Calendar, History CSV) | `Reviewer Flow (S-21 → S-23)` (`8:1435`) | **9** |
| `06 · Global Admin UI (9 Screens)` | `7:3` | **`S-24` → `S-32`** (Overview, Clubs, Users, Rooms, Rules, Audit) | `Global Admin Flow (S-24 → S-32)` (`8:1630`) | **29** |
| `07 · Register, Modals & System States (6 Screens)` | `34:2` | **`S-36` → `S-41`** (Splash, Register, Notifications, M3 Sheets, Camera Perm & Error, System States) | `Onboarding, Modals & States (S-36 → S-41)` (`34:6`) | **7** |
| **TOTAL** | — | **41 High-Fi Screens + 12 Wireframes** | **5 Interactive Flows** | **115+** |

---

## 2. UI Audit Summary & Fixes Applied (26 Dec 2026)

| # | Audit Finding | Fix Applied | Verified Result |
|---|---|---|---|
| 1 | **Desktop parity gap (20 missing screens)** | Built all remaining Auth, Student, Club Admin, Reviewer & Global Admin screens (`S-01` → `S-32`) matching exact desktop routes, copy, KPIs, and tabs | **32 / 32 screens complete** |
| 2 | **Brand logo mismatch** | Replaced `"CH"` blue badge with desktop ClubHub's official **`"C"` gradient mark** (`#3B82F6 → #6366F1 → #7C3AED`) + floating preview cards on `S-01` | Exact parity w/ `SignInPage.tsx` |
| 3 | **Unintended white fills from `createAutoLayout()`** | Refactored builder with `box()` clearing `fills = []` immediately on structural wrappers; cleaned 147 wrappers | Pastel halos glow properly; dark QR scanner `#0B1220` crisp |
| 4 | **Ops workspace mobile navigation missing** | Added dark floating pill **`Mobile/OpsBottomNav`** (`8:8`) tailored per role (`Overview/Events/Members/Reports`, `Inbox/Rooms/History`, `Overview/Clubs/Users/Rooms/Audit`) | Consistent 1-thumb mobile navigation |
| 5 | **Single-line text overflow (`M-12`, `S-26`)** | Applied `textAutoResize = "HEIGHT"` + explicit widths; enlarged `S-26` Description input to 2-line `56px` | **`0` overflowing text layers** on Pages 03, 04, 06 |
| 6 | **No clickable prototype flows** | Wired **104 `ON_CLICK → NAVIGATE`** dissolve transitions across all 4 UI pages + **4 Flow Starting Points** | Full click-through ready in Figma Present mode |
| 7 | **Font consistency check** | Asserted `Inter` across all screens | **`0` non-`Inter` text layers** (`913` nodes on P03, `497` on P04) |

---

## 3. Complete 41-Screen Parity Catalog (Desktop Route ↔ Mobile Screen ↔ Figma Node)

### 3.1 Auth, Student & Team Finder (`Page 03 · 2:3` · 14 Screens)

| ID | Mobile Screen | Desktop Route | Figma Frame Node | Kotlin Screen | Primary API |
|---|---|---|---|---|---|
| `S-01` | Sign In (`"C"` logo + floating previews) | `/login` | `8:30` | `LoginScreen.kt` | `POST /auth/login` |
| `S-02` | Accept / Decline Club Invite | `/invite/:token` | `8:80` | `AcceptInviteScreen.kt` | `POST /invitations/{token}/accept` |
| `S-03` | Reset Password | `/reset-password` | `8:126` | `ResetPasswordScreen.kt` | `POST /auth/password-reset/confirm` |
| `S-04` | Discover (hero, chips, week list) | `/discover` | `8:163` | `DiscoverScreen.kt` | `GET /activities/` |
| `S-05` | Activity Detail (spots bar, timeline, CTA) | `/activities/:id` | `8:258` | `ActivityDetailScreen.kt` | `POST /activities/{id}/registrations/` |
| `S-06` | Calendar (week strip, club color bars) | `/calendar` | `8:332` | `CalendarScreen.kt` | `GET /me/registrations/` |
| `S-07` | Clubs Directory (search, Follow toggles) | `/clubs` | `8:431` | `ClubsScreen.kt` | `GET /clubs/` |
| `S-08` | Club Public Page (cover, stats, depts) | `/clubs/:slug` | `8:520` | `ClubDetailScreen.kt` | `GET /clubs/{slug}/` |
| `S-09` | My Space (KPIs, dark QR card, CSV) | `/me` | `8:584` | `MySpaceScreen.kt` | `GET /me/registrations/` |
| `S-10` | Full-Screen QR Ticket (Offline Ready) | `/ticket` | `8:745` | `TicketScreen.kt` | ZXing + Room Offline |
| `S-11` | Settings & Alerts (4 tabs + role switch) | `/settings` | `8:876` | `SettingsScreen.kt` | `PATCH /auth/me` |
| `S-33` | **Team Finder Board (`US-36` · survey `n = 42`)** | `/activities/:id/teams` *(new)* | `18:9` | `TeamFinderScreen.kt` | `GET /activities/{id}/teams/` |
| `S-34` | **Post Solo Profile / Create Team (`US-36`)** | `/activities/:id/teams/new` *(new)* | `18:99` | `PostTeamListingScreen.kt` | `POST /activities/{id}/teams/` |
| `S-35` | **My Team & Incoming Requests (`US-36`)** | `/activities/:id/teams/me` *(new)* | `18:163` | `MyTeamScreen.kt` | `PATCH /teams/{id}/requests/{req_id}/` |

### 3.2 Club Admin (`Page 04 · 2:4` · 9 Screens)

| ID | Mobile Screen | Desktop Route | Figma Frame Node | Kotlin Screen | Primary API |
|---|---|---|---|---|---|
| `S-12` | Admin Overview (KPIs, 8w chart, To-do) | `/admin` | `8:943` | `AdminOverviewScreen.kt` | `GET /clubs/{slug}/stats/` |
| `S-13` | Admin Activities (tabs, live Scan CTA) | `/admin/activities` | `8:1016` | `AdminActivitiesScreen.kt` | `GET /activities/?club={id}` |
| `S-14` | New Activity 4-Step Wizard + **Conflict 409** | `/admin/activities/new` | `8:1072` | `NewActivityWizardScreen.kt` | `GET /rooms/{id}/availability/` |
| `S-15` | Manage Activity (broadcast, co-orgs, CSV) | `/admin/activities/:id` | `8:1133` | `ManageActivityScreen.kt` | `POST /activities/{id}/messages/` |
| `S-16` | **QR Door Scanner (Dark CameraX UI)** | `/admin/checkin/:id` | `8:1178` | `CheckInScannerScreen.kt` | `POST /activities/{id}/checkins/` |
| `S-17` | Members & Invitations (role guard) | `/admin/members` | `8:1224` | `AdminMembersScreen.kt` | `GET /clubs/{slug}/members/` |
| `S-18` | Club Approvals & Resubmit | `/admin/approvals` | `8:1291` | `AdminApprovalsScreen.kt` | `POST /approvals/{id}/resubmit/` |
| `S-19` | Reports & 4 UTF-8 BOM CSV Exports | `/admin/reports` | `8:1328` | `AdminReportsScreen.kt` | `GET /clubs/{slug}/attendance.csv` |
| `S-20` | Club Page Editor (live mini preview) | `/admin/club-page` | `8:1392` | `ClubPageEditorScreen.kt` | `PATCH /clubs/{slug}/page/` |

### 3.3 School Reviewer (`Page 05 · 7:2` · 3 Screens)

| ID | Mobile Screen | Desktop Route | Figma Frame Node | Kotlin Screen | Primary API |
|---|---|---|---|---|---|
| `S-21` | Reviewer Inbox (auto-checks, 3 decisions) | `/reviewer` | `8:1440` | `ReviewerInboxScreen.kt` | `POST /approvals/{id}/decision/` |
| `S-22` | Room Calendar (Approved / Held / Class) | `/reviewer/rooms` | `8:1498` | `ReviewerRoomsScreen.kt` | `GET /rooms/calendar/` |
| `S-23` | Decision History + Export CSV | `/reviewer/history` | `8:1567` | `ReviewerHistoryScreen.kt` | `GET /approvals/history/` |

### 3.4 Global Admin (`Page 06 · 7:3` · 9 Screens)

| ID | Mobile Screen | Desktop Route | Figma Frame Node | Kotlin Screen | Primary API |
|---|---|---|---|---|---|
| `S-24` | Platform Overview (KPIs, Needs Attention) | `/global` | `8:1635` | `GlobalDashboardScreen.kt` | `GET /platform/overview/` |
| `S-25` | All Clubs (status filter pills) | `/global/clubs` | `8:1717` | `GlobalClubsScreen.kt` | `GET /clubs/` |
| `S-26` | Add Club & First Admins (`needs_admin`) | `/global/clubs/new` | `8:1804` | `AddClubScreen.kt` | `POST /platform/clubs/` |
| `S-27` | Club Governance Detail (notes, archive) | `/global/clubs/:id` | `8:1841` | `GlobalClubScreen.kt` | `PATCH /platform/clubs/{id}/manage/` |
| `S-28` | Users & Roles (promote reviewer) | `/global/users` | `8:1883` | `GlobalUsersScreen.kt` | `POST /platform/users/reviewers/` |
| `S-29` | Rooms & Blocked Periods (exams) | `/global/rooms` | `8:1964` | `GlobalRoomsScreen.kt` | `POST /rooms/blocked-periods/` |
| `S-30` | Multi-Club Approvals (**Read-Only 403**) | `/global/approvals` | `8:2010` | `GlobalApprovalsScreen.kt` | `GET /approvals/` |
| `S-31` | Platform Rules (18:00, SLA, buffer) | `/global/rules` | `8:2056` | `GlobalRulesScreen.kt` | `PATCH /platform/rules/` |
| `S-32` | Immutable Audit Log (append-only + CSV) | `/global/audit` | `8:2110` | `GlobalAuditScreen.kt` | `GET /platform/audit/` |

### 3.5 Onboarding, Modals & System States (`Page 07 · 34:2` · 6 Screens)

| ID | Mobile Screen | Mobile Route | Figma Frame Node | Kotlin Screen / Composable | Primary API / Android Tech |
|---|---|---|---|---|---|
| `S-36` | Splash & Session Routing (auto-login check) | `/splash` | `34:11` | `SplashScreen.kt` | `GET /auth/me` + EncryptedPrefs |
| `S-37` | Student Register (`@estin.dz`, year, speciality) | `/register` | `34:43` | `RegisterScreen.kt` | `POST /auth/register` |
| `S-38` | Notifications Feed (bell destination, mark read) | `/notifications` | `34:101` | `NotificationsScreen.kt` | `GET /me/notifications/` |
| `S-39` | Material 3 Bottom Sheets (Cancel Ticket & Invite) | `/modals` | `34:174` | `ModalBottomSheet` overlays | `DELETE /registrations/{id}/` · `POST /invitations/` |
| `S-40` | CameraX Permission & Scan Error / Duplicate Cards | `/admin/checkin/perm` | `34:229` | `CameraPermissionOverlay.kt` | Android `CAMERA` runtime permission + HTTP 404/409 |
| `S-41` | System States (Offline Room DB, Shimmer, Empty, Error) | `/states` | `34:272` | `SystemStateComponents.kt` | `NetworkMonitor` + Room DB cache |

---

## 4. Design Tokens & Components (`Page 01 · 0:1`)

- **Font**: `Inter` (`Regular` 400, `Medium` 500, `Semi Bold` 600, `Bold` 700, `Extra Bold` 800)
- **Accent**: `#0062E0` (`EstinBlue`), `#004FC0` (`EstinBlueStrong`), `#E3EEFF` (`EstinBlueSoft`), Official Logo `#3B82F6 → #7C3AED`
- **Ink**: `#0B1220` primary, `#364152` secondary, `#566173` tertiary
- **Semantics**: Green `#15803D` / `#E4F7EC` · Orange `#B45309` / `#FEF3C7` · Red `#B91C1C` / `#FEE2E2` · Violet `#6D28D9` / `#EFE8FF`
- **Shapes**: Card `28dp`, Row `20dp`, Input `16dp`, Pill `999dp`, min touch target `48 × 48dp`
- **Reusable Figma Components**: `Mobile/Button/Primary` (`3:118`), `Mobile/Button/Secondary` (`3:120`), `Mobile/Chip/Filter` (`3:122`), `Mobile/Chip/Status` (`3:124`), `Mobile/BottomNav` (`3:127`), `Mobile/ActivityCard` (`3:140`), `Mobile/BrandLogo` (`8:6`), `Mobile/OpsBottomNav` (`8:8`).
