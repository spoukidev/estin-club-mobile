# ClubHub Mobile (Android · Kotlin) — Architecture, Team Tasks & Delivery Plan

> **Projet SIG ESTIN · Module Mobile** — Native Android (**Kotlin + Jetpack Compose**) companion app for **ClubHub** (*Gestion des clubs et des activités*), consuming the existing Django REST API (`/api/v1/`) built in the Scrum module.
>
> **Companion documents:**
> - UI, Wireframes & Figma handoff: [`MOBILE-UI-AND-WIREFRAMES.md`](MOBILE-UI-AND-WIREFRAMES.md)
> - Interactive HTML UI Prototype: [`mobile-ui-preview.html`](mobile-ui-preview.html)
> - Live Figma File (Wireframes + High-Fi UI + Design System): [`ClubHub Mobile — Wireframes & UI (Kotlin Android)`](https://www.figma.com/design/L2z5ab5Xzm7IBbbj5Ksoxy)
> - Existing REST API Contract: [`../api.md`](API-CONTRACT.md)
> - Existing Web Architecture: [`../architecture.md`](https://github.com/spoukidev/estin-club/blob/main/docs/architecture.md)

---

## 1. Executive Summary & Strategic Decisions

| Decision | Choice | Rationale |
|---|---|---|
| **Platform & Language** | Android Native · **Kotlin** (2.1+) | Required by the Mobile module; first-class tooling, Coroutines, Flow, type safety |
| **UI Toolkit** | **Jetpack Compose** + Material 3 | Matches ClubHub's component/token design system; drastically less boilerplate than XML Views |
| **Architecture Pattern** | **MVVM + Clean Layers** (UI → ViewModel → Domain/Repo → Data) | Testable, lifecycle-safe, standard Google Android architecture |
| **Backend Strategy** | Reuse existing **Django + DRF + SimpleJWT** (`/api/v1/`) | Zero duplicated business rules (atomic capacity locking, buffer-aware room conflicts, RBAC, audit log) |
| **Scope (v1.0 Mobile)** | **Student** (8 screens) + **Club Admin QR Door Check-in** (3 screens) + **Reviewer Inbox** (1 screen) | Focuses on high-value mobile flows; heavy Global Admin tables remain web-only |
| **Offline Capability** | **Room DB** cache for upcoming activities & **Offline QR Ticket** | Campus basements/amphis frequently lose signal at workshop doors |
| **Target SDK** | `minSdk = 26` (Android 8.0), `targetSdk = 36`, `compileSdk = 36` | Matches locally detected SDK `android-36.1` (`build-tools` `36.1.0` / `37.0.0`) |

> **Local Environment Check (Verified 26 Dec 2026):**
> - Android SDK detected at `C:/Users/AW info/AppData/Local/Android/Sdk` with `platforms/android-36.1` and `build-tools` `36.1.0` / `37.0.0`.
> - **Action required before compiling:** `java`/`javac`, `gradle`, and Android Studio were not found in default paths/`PATH`. Each developer should install **Android Studio** (bundles JDK 21 + Gradle + Emulator) or standalone JDK 17/21.

---

## 2. System & Mobile App Architecture

### 2.1 Container Overview

```mermaid
flowchart LR
    subgraph Mobile["Android App (estin-club/mobile/ · Kotlin + Compose)"]
        UI["Jetpack Compose Screens\n(M-01 → M-12 · Material 3)"]
        VM["ViewModels\n(StateFlow<UiState>)"]
        REPO["Repositories\n(Single Source of Truth)"]
        LOCAL["Room DB (Offline QR + Cache)\n+ DataStore (JWT Tokens)"]
        NET["Retrofit + OkHttp\n(AuthInterceptor + JWT Authenticator)"]
        CAM["CameraX + ML Kit\n(QR Scanner) & ZXing (QR Gen)"]
    end

    API["ClubHub Django REST API\n/api/v1/ · SimpleJWT"]
    DB[("SQLite (dev) /\nPostgreSQL (prod)")]

    UI --> VM
    UI --> CAM
    VM --> REPO
    REPO --> LOCAL
    REPO --> NET
    NET -->|"HTTPS / JSON + Bearer JWT\n(10.0.2.2:8000 in emulator)"| API
    API --> DB
```

### 2.2 Clean MVVM Layer Flow

```mermaid
flowchart TD
    Screen["Composable Screen\n(Stateless UI, renders UiState)"] -->|"Events / Intents"| VM["ViewModel\n(@HiltViewModel, Coroutines)"]
    VM -->|"Calls suspend / Flow"| UC["Use Cases (Optional Domain Rules)\ne.g. CheckInTicketUseCase"]
    UC --> Repo["Repository Interface & Impl\n(Offline-first where needed)"]
    Repo --> Remote["RemoteDataSource\n(ClubHubApi via Retrofit)"]
    Repo --> Local["LocalDataSource\n(Room DAOs + Encrypted DataStore)"]
    Remote -->|"DTO → Domain Mapper"| Repo
    Local -->|"Entity → Domain Mapper"| Repo
    Repo -->|"Result<T> / Flow<T>"| VM
    VM -->|"StateFlow<ScreenUiState>"| Screen
```

### 2.3 JWT Authentication & Auto-Refresh Flow

SimpleJWT issues a **15-minute access token** and a **7-day rotating refresh token** (blacklisted on rotation/logout).

```mermaid
sequenceDiagram
    participant App as Android OkHttp
    participant Store as Encrypted DataStore
    participant API as Django /api/v1/

    App->>Store: Read access_token
    App->>API: GET /me/registrations/ (Bearer access_token)
    API-->>App: 401 Unauthorized (token expired)
    Note over App: OkHttp Authenticator (synchronized mutex)
    App->>Store: Read refresh_token
    App->>API: POST /auth/refresh { refresh }
    alt Refresh valid
        API-->>App: 200 { access, refresh (rotated) }
        App->>Store: Save new access + refresh pair
        App->>API: Retry original GET /me/registrations/
        API-->>App: 200 OK
    else Refresh expired / blacklisted
        API-->>App: 401 Unauthorized
        App->>Store: Clear tokens
        App-->>App: Emit SessionExpired → Navigate to Login (M-01)
    end
```

---

## 3. Recommended Tech Stack & Dependencies

| Category | Library / Tool | Purpose |
|---|---|---|
| **Language** | Kotlin `2.1.x` + Coroutines & Flow | Async networking, reactive state |
| **UI** | Jetpack Compose BOM + Material 3 | Declarative UI matching ClubHub tokens |
| **Navigation** | Navigation Compose (`2.8+`, type-safe routes) | 4-tab bottom nav + full-screen routes + role graphs |
| **DI** | Dagger Hilt (`2.52+`) | Singleton Retrofit, OkHttp, Room, Repositories |
| **Networking** | Retrofit 2 + OkHttp 4 + Kotlinx Serialization | REST JSON client, logging (debug only), JWT Authenticator |
| **Local Auth Storage** | DataStore Preferences (+ Tink / EncryptedSharedPrefs) | Safe storage of `access`, `refresh`, user prefs, demo toggle |
| **Offline Database** | Room (`2.7+`) | Cached activities, clubs, **offline QR tickets**, pending sync queue |
| **QR Generation** | `com.google.zxing:core` | Render crisp `Bitmap` QR codes for `ticket_code` (`BC-0824`) |
| **QR Scanning** | CameraX + Google ML Kit Barcode Scanning | Zero-lag door check-in scanner (`M-10`) with torch control |
| **Images / Fonts** | Coil 3 + Bundled `Inter` TTF (`res/font/`) | Club avatars/banners and exact Inter typography parity |
| **Background Work** | WorkManager | Local 24h activity reminder notifications |
| **Calendar / Share** | Android `CalendarContract` Intent + `ACTION_SEND` | Native "Add to Android Calendar" and share activity |
| **Testing** | JUnit 5/4, MockK, Turbine, Compose UI Test, Espresso | Unit, ViewModel Flow, Repository, and UI E2E tests |
| **CI/CD** | GitHub Actions (`.github/workflows/android.yml`) | Build check, lint, unit tests, upload debug APK artifact |

---

## 4. Target Project Structure (`estin-club/mobile/`)

```text
estin-club/mobile/
├── build.gradle.kts
├── settings.gradle.kts
├── gradle/libs.versions.toml
└── app/
    ├── build.gradle.kts                  # Flavors: dev (10.0.2.2) / prod (Render HTTPS)
    └── src/main/
        ├── AndroidManifest.xml           # INTERNET, CAMERA, POST_NOTIFICATIONS
        ├── res/
        │   ├── font/                     # inter_regular, medium, semibold, bold, extrabold
        │   └── xml/network_security_config.xml  # Allow HTTP only to 10.0.2.2 in debug
        └── java/dz/estin/clubhub/
            ├── ClubHubApp.kt             # @HiltAndroidApp
            ├── MainActivity.kt           # Edge-to-edge, ClubHubTheme, ClubHubNavHost
            ├── core/
            │   ├── designsystem/
            │   │   ├── Color.kt          # Exact ClubHub hex tokens + club gradients
            │   │   ├── Type.kt           # Inter scale (Display 32 → Caption 12)
            │   │   ├── Shape.kt          # Card 28dp, Row 20dp, Input 16dp, Pill 999
            │   │   ├── Theme.kt          # MaterialTheme wrapper + GlassCard modifier
            │   │   └── components/       # PrimaryButton, FilterChip, StatusBadge, ClubMark, BottomNav
            │   ├── network/              # AuthInterceptor, TokenAuthenticator, ApiResult, NetworkMonitor
            │   ├── storage/              # TokenStore (DataStore), AppPreferences
            │   ├── database/             # ClubHubDatabase (Room), DAOs, Entities
            │   ├── qr/                   # QrBitmapGenerator (ZXing), QrCodeAnalyzer (ML Kit)
            │   └── util/                 # CampusTime (Africa/Algiers), CalendarIntent, ShareIntent
            ├── data/
            │   ├── remote/               # ClubHubApi.kt + DTOs (Auth, Club, Activity, Approval, Notif)
            │   ├── mapper/               # DTO <-> Entity <-> Domain mappers
            │   └── repository/           # AuthRepo, ActivityRepo, ClubRepo, TicketRepo, OpsRepo
            ├── domain/
            │   └── model/                # User, Club, Activity, Ticket, Registration, ApprovalRequest
            └── feature/
                ├── auth/                 # LoginScreen (M-01), RegisterScreen, ResetPasswordScreen
                ├── discover/             # DiscoverScreen (M-02) + DiscoverViewModel
                ├── activity/             # ActivityDetailScreen (M-03) + ActivityDetailViewModel
                ├── calendar/             # CalendarScreen (M-04) + CalendarViewModel
                ├── clubs/                # ClubsScreen (M-05) + ClubDetailScreen
                ├── myspace/              # MySpaceScreen (M-06), TicketScreen (M-07)
                ├── settings/             # NotificationsScreen & SettingsScreen (M-08)
                ├── admin/                # AdminActivitiesScreen (M-09), CheckInScannerScreen (M-10), RosterScreen (M-11)
                └── reviewer/             # ReviewerInboxScreen (M-12) + DecisionSheet
```

---

## 5. Complete API Endpoint Mapping (Mobile Screen → Django `/api/v1/`)

| Screen | Action | Method & Endpoint | Auth | Offline Behavior |
|---|---|---|---|---|
| **M-01** Login | Sign in | `POST /api/v1/auth/login` | Public | Clear error on no network |
| **WF-02** Register | Student signup | `POST /api/v1/auth/register` | Public | Requires network |
| **WF-03** Forgot PW | Request reset email | `POST /api/v1/auth/password-reset` | Public | Requires network |
| *(Background)* | Rotate JWT | `POST /api/v1/auth/refresh` | Refresh token | Auto-retry once |
| **M-08** Settings | Sign out | `POST /api/v1/auth/logout` | Bearer | Clear local DB + DataStore |
| **M-02** Discover | Browse & filter | `GET /api/v1/activities/?search=&activity_type=&from=&to=` | Public / Bearer | Serve cached Room list + banner |
| **M-03** Detail | Load single activity | `GET /api/v1/activities/{id}/` | Public / Bearer | Cached summary |
| **M-03** Detail | 1-tap sign up | `POST /api/v1/activities/{id}/registrations/` | Bearer | Queue disabled (needs server lock) |
| **M-07** Ticket | Cancel registration | `DELETE /api/v1/activities/{id}/registrations/me/` | Bearer | Requires network |
| **M-04** Calendar | Campus & my events | `GET /api/v1/activities/` + `GET /api/v1/me/registrations/` | Bearer | Serve cached Room schedule |
| **M-05** Clubs | List clubs | `GET /api/v1/clubs/?search=&category=` | Public / Bearer | Cached Room list |
| **M-05** Clubs | Follow / Unfollow | `POST` / `DELETE /api/v1/clubs/{id_or_slug}/follow/` | Bearer | Optimistic UI + rollback on error |
| **M-06** My Space | Profile & stats | `GET /api/v1/auth/me` + `GET /api/v1/me/history/` | Bearer | Cached profile |
| **M-06 / M-07** | Upcoming QR Tickets | `GET /api/v1/me/registrations/` | Bearer | **Full offline QR via Room DB** |
| **M-06** My Space | Export history CSV | `GET /api/v1/me/history.csv` | Bearer | Share/Save via Android `DownloadManager` |
| **M-08** Alerts | Notifications & read | `GET /api/v1/me/notifications/`, `PATCH .../read/`, `POST .../mark-all-read/` | Bearer | Cached last 50 alerts |
| **M-08** Settings | Update profile / prefs | `PATCH /api/v1/auth/me`, `PATCH /api/v1/me/notification-prefs/` | Bearer | Requires network |
| **M-09** Admin | Club activities | `GET /api/v1/activities/?club={id}` + `GET /api/v1/clubs/{slug}/stats/` | Club Admin | Refresh on resume |
| **M-10** Scanner | QR check-in / undo | `POST /api/v1/activities/{id}/checkins/` `{ ticket_code, undo }` | Club Admin | Show offline warning (future queue) |
| **M-11** Roster | Attendee list | `GET /api/v1/activities/{id}/registrations/` | Club Admin | Cached during event window |
| **M-12** Reviewer | Pending queue | `GET /api/v1/approvals/?status=pending` | Reviewer | Requires network |
| **M-12** Reviewer | Decision | `POST /api/v1/approvals/{id}/decision/` `{ decision, comment }` | **Reviewer only** | Requires network |
| **S-33** Team Finder | Browse teams / solos | `GET /api/v1/activities/{id}/teams/` & `/team-requests/` *(planned `US-36`)* | Bearer | Cached list |
| **S-34** Post Listing | Publish solo / team | `POST /api/v1/activities/{id}/teams/` or `/team-requests/` *(planned `US-36`)* | Bearer | Requires network |
| **S-35** My Team | Accept / decline match | `PATCH /api/v1/teams/{team_id}/requests/{req_id}/` *(planned `US-36`)* | Bearer | Requires network |

---

## 6. Backend Adaptation Checklist (Minimal Changes Needed)

The existing Django API already handles 95% of mobile requirements! Only these small updates are needed:

1. **Emulator Host Access (`backend/config/settings.py`)**:
   - Run locally with: `DJANGO_DEBUG=1` and `DJANGO_ALLOWED_HOSTS=localhost,127.0.0.1,10.0.2.2` (plus your PC's Wi-Fi IP e.g. `192.168.1.x` for testing on a real Android phone).
2. **Android Network Security Config (`mobile/.../network_security_config.xml`)**:
   - Permit cleartext HTTP **only in `debug` build** for `10.0.2.2` / `localhost` / local dev IP. Production builds enforce HTTPS strictly.
3. **CORS**:
   - Not required for native Android OkHttp requests (only browsers enforce CORS).
4. **Pagination & Query Consistency**:
   - Verify all list endpoints return DRF `PageNumberPagination` (`count`, `next`, `previous`, `results`).
5. **Time Zone Alignment**:
   - All `starts_at` / `ends_at` timestamps are returned in ISO-8601 (`Africa/Algiers`, UTC+1). Parse using `java.time.OffsetDateTime` + `ZoneId.of("Africa/Algiers")`.
6. **Optional Nice-to-Have (Sprint 3)**:
   - Add `DeviceToken` model (`POST /api/v1/me/devices/`) only if the team decides to implement **Firebase Cloud Messaging (FCM)** push notifications in addition to local WorkManager reminders.
   - Add `GET /api/v1/activities/{id}/registrations/` lightweight `?compact=true` or confirm payload size is fast on 4G.
7. **Demo Seed Verification**:
   - Ensure `seed_clubhub` creates realistic upcoming published events, one student with tickets (`a.benali@estin.dz`), one club admin (`k.mansouri@estin.dz`), and one reviewer (`s.review@estin.dz`) with at least 2 pending approvals so the live mobile demo works seamlessly.

---

## 7. Mobile Backlog & User Stories

| ID | Story | Prio | Sprint | Screens | Owner (Android / Back) |
|---|---|---|---|---|---|
| `MOB-EN-01` | Scaffold Kotlin + Compose + Hilt + Material 3 project, `Color/Type/Shape` tokens & CI workflow | M | S1 | All | Kader / Haroun |
| `MOB-EN-02` | Networking layer: Retrofit, OkHttp, `AuthInterceptor`, synchronized JWT `TokenAuthenticator`, DataStore | M | S1 | All | Kader / Dadi |
| `MOB-EN-03` | Room DB setup for offline activities, clubs & QR tickets + `NetworkMonitor` banner | M | S2 | M-02, M-06, M-07 | Kader / Haroun |
| `MOB-US-01` | Sign in, Register & Forgot Password with validation + guest browsing | M | S1 | M-01, WF-02, WF-03 | Kader / Dadi |
| `MOB-US-02` | Discover feed: search, type chips, featured hero card, pull-to-refresh, empty/error states | M | S1 | M-02 | Massi / Dadi |
| `MOB-US-03` | Activity detail: live spots bar, program timeline, 1-tap sign up / waitlist, share intent | M | S1 | M-03 | Massi / Dadi |
| `MOB-US-04` | Calendar week strip + "All campus / My schedule" toggle color-coded by club | M | S2 | M-04 | Massi / Yehya |
| `MOB-US-05` | Clubs directory + Club detail page + Follow/Unfollow optimistic toggle | M | S2 | M-05 | Massi / Dadi |
| `MOB-US-06` | My Space: profile stats, upcoming tickets, participation history + CSV export share | M | S2 | M-06 | Massi / Dadi |
| `MOB-US-07` | Full-screen QR Ticket pass (ZXing), **offline ready**, Add to Android Calendar, cancel registration | M | S2 | M-07 | Massi / Haroun |
| `MOB-US-08` | Notifications feed (mark read / mark all), preferences toggles, profile edit, password change, logout | S | S2 | M-08 | Massi / Yehya |
| `MOB-US-09` | Club Admin activities dashboard + live KPIs + status filter tabs | M | S3 | M-09 | Kader / Yehya |
| `MOB-US-10` | **Live CameraX + ML Kit QR Door Scanner**, torch toggle, manual code entry, success toast + Undo | M | S3 | M-10 | Kader / Yehya |
| `MOB-US-11` | Attendee Roster with search, status pills & manual check-in toggle | S | S3 | M-11 | Kader / Dadi |
| `MOB-US-12` | Reviewer Approval Inbox with live auto-checks (room, capacity, >18:00), mandatory comment, 3 decisions | S | S3 | M-12 | Spouki / Yehya |
| `MOB-US-13` | Local 24h activity reminder notifications via WorkManager | C | S3 | Bg | Haroun / Yehya |
| `MOB-US-14` | Signed release APK + Usability Test on real Android device + Demo Video | M | S3 | All | Haroun / Spouki |
| `MOB-US-15` | **Team Finder (`US-36` · ESTIN survey `n = 42`)**: Browse open teams & solo students, post skills/roles listing, send & accept/decline join requests, privacy-safe contact reveal after match | S | S3 / Post-v1.0 | `S-33`, `S-34`, `S-35` | Spouki / Massi / Dadi |

---

## 8. Individual Task Breakdown — Every Group Member

> Mirrors the exact **6-member ClubHub team** from [`docs/scrum/README.md`](https://github.com/spoukidev/estin-club/blob/main/docs/scrum/README.md). Each member has clear ownership, branch prefixes, concrete deliverables, and verification criteria.

### 1. HAMOUDI Ahmed Iyad (*Spouki*) — Product Owner · UX/UI Lead · Reviewer Screen Support
- **Branch prefix:** `design/mobile-*`, `feat/mobile-reviewer-*`
- **Primary Ownership:** Figma Wireframes & High-Fi UI, Mobile Design System parity, Usability Test #2 (Mobile), Reviewer Approval UI support.
- **Tasks:**
  1. Finalize & present the **Figma Mobile file** ([`ClubHub Mobile`](https://www.figma.com/design/L2z5ab5Xzm7IBbbj5Ksoxy)) — validate 12 wireframes (`WF-01`–`WF-12`) + 12 High-Fi screens (`M-01`–`M-12`) with the team & professor.
  2. Export SVG vector icons & ClubHub brand logo / app adaptive launcher icon (`mipmap-anydpi-v26`) as Android Vector Drawables (`res/drawable/`).
  3. Bundle `Inter` font weights (`Regular`, `Medium`, `SemiBold`, `Bold`, `ExtraBold`) and verify `Color.kt`, `Type.kt`, `Shape.kt` against Figma tokens.
  4. Implement / co-review **`ReviewerInboxScreen.kt` (`M-12`)** with live automatic checks (Room free / Capacity / After 18:00) and decision sheet.
  5. Maintain the mobile backlog (`MOB-US-01`–`14`), run **Usability Test (Android)** with 3–5 ESTIN students (time to find + register + open QR ticket < 45 s), and write the mobile UX report + slide deck.
- **Done when:** All Figma assets exported, adaptive icon in place, `M-12` matches spec, usability feedback triaged, final demo script approved.

---

### 2. BENMERIEM Abdelkader (*Kader*) — Scrum Master · Lead Android Developer
- **Branch prefix:** `feat/mobile-core-*`, `feat/mobile-admin-*`
- **Primary Ownership:** App shell, Navigation Compose, DI (Hilt), Retrofit/OkHttp JWT stack, Auth screens, Club Admin & QR Scanner (`M-09`–`M-11`).
- **Tasks:**
  1. Scaffold `estin-club/mobile/` Gradle project (`libs.versions.toml`, Compose BOM, Material 3, Hilt, `dev`/`prod` build flavors with `BASE_URL`).
  2. Build `core/designsystem/` reusable components (`ClubHubPrimaryButton`, `GlassCard`, `FilterChip`, `StatusBadge`, `ClubMark`, floating `BottomNavBar`).
  3. Build `core/network/` (`ClubHubApi.kt`, `AuthInterceptor`, synchronized **`TokenAuthenticator`** for `/auth/refresh` rotation, `ApiResult` sealed class).
  4. Build `core/storage/TokenStore.kt` (encrypted DataStore) + `SessionManager` emitting `SessionExpired`.
  5. Implement **`M-01` Login**, **`WF-02` Register**, **`WF-03` Forgot Password** + guest browsing mode + role-based routing (Student / Club Admin / Reviewer).
  6. Implement **`M-09` Club Admin Activities**, **`M-10` CameraX + ML Kit QR Door Check-in Scanner** (runtime `CAMERA` permission, torch, manual code fallback, haptic + green toast + Undo), and **`M-11` Attendee Roster**.
  7. Run Scrum ceremonies (Daily stand-ups, sprint reviews, PR reviews).
- **Done when:** Auto-refresh handles 401 cleanly with zero infinite loops; real QR scan marks check-in on Django DB and Undo reverses it; all PRs pass CI.

---

### 3. BENGADI Massiouane (*Massi*) — Android UI Developer (Student Flows)
- **Branch prefix:** `feat/mobile-student-*`
- **Primary Ownership:** All core Student-facing Compose screens (`M-02` through `M-08`).
- **Tasks:**
  1. Implement **`M-02` DiscoverScreen** — greeting header, debounced search bar, horizontal filter chips (`This week`, `Workshop`, `Hackathon`, `Culture`), Bytecraft featured hero card, pull-to-refresh (`PullToRefreshBox`), skeleton loading & empty/error states.
  2. Implement **`M-03` ActivityDetailScreen** — gradient hero banner, share intent (`ACTION_SEND`), date/room tiles, live capacity progress bar, program timeline, sticky 1-tap Sign up / Waitlist CTA with confirmation sheet.
  3. Implement **`M-04` CalendarScreen** — interactive week strip (`Mon 7`–`Sun 13`), `All campus / My schedule` segmented toggle, club color-coded agenda cards.
  4. Implement **`M-05` ClubsScreen & ClubDetailScreen** — searchable club directory, category chips, optimistic Follow/Unfollow toggle with rollback on failure.
  5. Implement **`M-06` MySpaceScreen** — profile KPI tiles, dark-navy Next Ticket card with mini QR, upcoming list, CSV participation history download/share via `FileProvider`.
  6. Implement **`M-07` TicketScreen** — full-screen ZXing QR code (`BC-0824`), brightness boost tip, green **OFFLINE READY** pill, **Add to Android Calendar** (`CalendarContract`), cancel registration dialog.
  7. Implement **`M-08` Notifications & Settings** — unread/read alerts, mark all read, profile editor (`PATCH /auth/me`), notification toggle prefs, password change, logout.
- **Done when:** Every student screen renders Loading / Success / Empty / Error / Offline states cleanly on `360dp` and `412dp` screen widths, with `48dp` minimum touch targets.

---

### 4. GOUHMAZ Abdelkader (*Dadi*) — Lead Backend Developer (Core API & Mobile Compatibility)
- **Branch prefix:** `chore/backend-mobile-*`, `test/backend-mobile-*`
- **Primary Ownership:** Auth, Clubs, Activities, Registrations API stability for Android clients & DTO contract verification.
- **Tasks:**
  1. Update `backend/config/settings.py` docs & `.env.example` to include `10.0.2.2` and LAN IP guidance for Android emulator & physical device testing.
  2. Audit & lock exact JSON response schemas for `/auth/*`, `/clubs/*`, `/activities/*`, `/me/registrations/`, `/me/history/` and share sample JSON payloads in `docs/mobile/fixtures/` for Compose previews & unit tests.
  3. Verify **JWT rotation + blacklist** concurrency when multiple parallel Android OkHttp requests receive `401` simultaneously (test race condition & document expected behavior for Kader's `TokenAuthenticator`).
  4. Confirm `POST /activities/{id}/registrations/` race-condition lock (`select_for_update`) returns clean `409` or `waitlist` status code with human-readable `detail` string for mobile snackbars.
  5. Verify `GET /me/history.csv` returns proper `Content-Disposition` filename & UTF-8 BOM for Android share sheet.
- **Done when:** All existing 61 Django tests pass + mobile contract tests added; fixture JSONs committed; Kader's emulator connects smoothly to `http://10.0.2.2:8000/api/v1/`.

---

### 5. AZIZI Yahya (*Yehya*) — Backend Developer (Check-in, Approvals & Notifications)
- **Branch prefix:** `feat/backend-mobile-ops-*`
- **Primary Ownership:** Door check-in API edge cases, Reviewer approvals API, notifications & optional push/reminder support.
- **Tasks:**
  1. Verify & harden `POST /api/v1/activities/{id}/checkins/` for rapid QR scanning: duplicate scan response (`already_checked_in` timestamp), invalid/wrong-event ticket code (`404`/`400` with clear message), `undo: true` reversal, and exact `checked_in_count` / `capacity` in response so `M-10` updates live.
  2. Verify `GET /api/v1/approvals/?status=pending` includes compact `checks` array (`room_free`, `capacity_fits`, `supervisor_ok`) + club short/name so `M-12` needs only **one** network call.
  3. Verify `POST /api/v1/approvals/{id}/decision/` returns clear error message when mandatory `comment` is blank or an automatic check fails.
  4. Test `PATCH /api/v1/me/notifications/{id}/read/` and `mark-all-read/` + `dedupe_key` behavior on double-taps from flaky mobile networks.
  5. *(Optional stretch)* Design & implement `POST /api/v1/me/devices/` for FCM push notification token registration if team enables push alerts.
- **Done when:** Rapid QR scan & duplicate scan tests pass; single-call Reviewer inbox payload verified; flaky-network idempotency confirmed.

---

### 6. HIMEUR Haroun (*Haroun*) — Database, QA, Offline Sync, CI/CD & Release
- **Branch prefix:** `ci/android-*`, `feat/mobile-offline-*`, `test/mobile-*`
- **Primary Ownership:** Room DB offline caching, WorkManager reminders, GitHub Actions Android CI, QA test suite, APK signing & release.
- **Tasks:**
  1. Implement **Room DB (`ClubHubDatabase.kt`)** entities & DAOs for `CachedActivity`, `CachedClub`, and `CachedTicket` (so `M-07` QR ticket opens instantaneously with airplane mode ON!).
  2. Add `NetworkMonitor` (`ConnectivityManager.NetworkCallback`) driving the subtle "Offline — showing saved data" banner.
  3. Implement **WorkManager 24h local reminder** (`ReminderWorker.kt`) scheduling a notification for registered activities (respecting Android 13+ `POST_NOTIFICATIONS` permission).
  4. Create **`.github/workflows/android.yml`** running `./gradlew lintDebug testDebugUnitTest assembleDebug` on every PR touching `mobile/` and uploading the debug APK artifact.
  5. Write **unit tests** (ViewModels with Turbine, JWT Authenticator with MockWebServer, QR mapper) + **Compose UI tests** for Login → Discover → Sign up → QR Ticket.
  6. Update `seed_clubhub` (if needed) with fresh future-dated activities matching the demo date, verify release APK build (`assembleRelease` with ProGuard/R8 rules), and run final device smoke test checklist.
- **Done when:** Airplane-mode ticket display works; Android CI is green; ≥ 15 automated mobile tests pass; installable APK tested on a real Android phone.

---

## 9. 3-Sprint Delivery Roadmap (Mobile Module)

| Sprint | Suggested Window | Goal | Key Deliverables |
|---|---|---|---|
| **Sprint M1 · Foundation & Student Discovery** | Week 1–2 | Login & browse live activities on Android | Gradle scaffold, Design System tokens, Retrofit + JWT refresh, `M-01`, `M-02`, `M-03`, CI workflow green, backend `10.0.2.2` verified |
| **Sprint M2 · Complete Student Experience & Offline** | Week 3–4 | Register, view offline QR ticket, calendar, clubs & alerts | Room DB offline cache, `M-04`, `M-05`, `M-06`, `M-07` (ZXing QR + Calendar intent), `M-08`, CSV share, unit tests |
| **Sprint M3 · Mobile Ops, QA & Release** | Week 5–6 | Live QR door check-in, Reviewer inbox & signed APK | `M-09`, `M-10` (CameraX + ML Kit QR), `M-11`, `M-12`, WorkManager 24h reminder, Usability Test #2, signed APK + demo |

---

## 10. Security, NFRs & Testing Checklist

- **Secrets & Tokens:** Never commit `local.properties`, `.jks` keystores, or API keys. Store JWT tokens via encrypted DataStore / Android Keystore (Tink); never log `Authorization` headers in release builds (`HttpLoggingInterceptor.Level.NONE` in release).
- **Network Security:** Strict HTTPS in `prod`; cleartext allowed **only** in `debug` build variant for `10.0.2.2` / `localhost`.
- **RBAC Enforcement:** Hide Club Admin / Reviewer navigation entries for regular students, **and** rely on backend `403` enforcement as source of truth.
- **Performance Targets:** Cold start `< 2.0 s`, Discover feed scroll `60 fps`, QR scan detection `< 500 ms`, APK size `< 25 MB` (with R8 + ABI splits).
- **Accessibility:** Minimum `48 × 48 dp` touch targets, `contentDescription` on all icons/QR codes, WCAG AA contrast (`≥ 4.5:1`), respects Android font scaling up to `1.5×`.
- **Offline UX:** Airplane-mode test must open `M-07` QR Ticket, `M-02` cached feed, and `M-04` cached schedule without crashing.

---

## 11. Risk Register

| Risk | Probability | Impact | Mitigation |
|---|---|---|---|
| Camera permission denied / emulator has no real webcam | High | Medium | Provide manual ticket-code input (`BC-0824`) right below viewfinder in `M-10`; test camera on a real Android phone |
| Local machine missing JDK / Android Studio | High | High | Install Android Studio (bundles JDK 21) on Day 1 of Sprint M1 before coding |
| Simultaneous 401 token refreshes revoke valid token | Medium | High | Synchronize OkHttp `TokenAuthenticator` with `Mutex` + double-check stored access token before calling `/auth/refresh` |
| Backend Render free-tier cold start during live demo | Medium | High | Run Django locally on laptop (`10.0.2.2` / Wi-Fi hotspot) for demo + keep Room offline cache as fallback |
| Campus Wi-Fi blocks local IP between phone and laptop | Medium | Medium | Use USB `adb reverse tcp:8000 tcp:8000` (maps phone's `localhost:8000` directly to laptop's Django server!) |

> **Pro tip for live demos on a physical phone:**
> Run `adb reverse tcp:8000 tcp:8000` over USB — the Android phone reaches Django cleanly at `http://127.0.0.1:8000/api/v1/` with zero Wi-Fi firewall issues!
