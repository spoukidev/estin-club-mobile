# ClubHub — REST API Contract (`/api/v1/`)

This document specifies the live REST API exposed by `backend/` (Django + Django REST Framework) and consumed by `frontend/src/lib/api.ts` (mapped via `frontend/src/lib/django.ts`).

- **Base URL:** `http://localhost:8000/api/v1/` (proxied by Vite at `/api/v1`)
- **Authentication:** `Authorization: Bearer <access_token>` (SimpleJWT — access 15 min, refresh 7 days with rotation and blacklisting on logout)
- **Pagination:** DRF `PageNumberPagination`, `PAGE_SIZE = 20`: `{ "count": number, "next": string | null, "previous": string | null, "results": [...] }`
- **Errors:** `{ "detail": "Human-readable message" }` or field validation map `{ "field": ["Error message"] }`
- **CSV Security:** All `.csv` endpoints return `Content-Type: text/csv; charset=utf-8` with UTF-8 BOM (`\ufeff`) for Excel compatibility (French/Arabic names) and prefix formula-injection characters (`=`, `+`, `-`, `@`, `\t`, `\r`) with `'`.

---

## Health

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| `GET` | `/api/v1/health/` | Public | Returns `{"status": "ok", "service": "clubhub-backend", "phase": 3}` |

---

## 1. Accounts & Authentication (`accounts`)

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| `POST` | `/api/v1/auth/register` | Public | Create a student account (`email`, `password`, `first_name`, `last_name`) |
| `POST` | `/api/v1/auth/login` | Public (rate-limited `20/min`) | Obtain `{ access, refresh, user }` JWT pair |
| `POST` | `/api/v1/auth/refresh` | Public | Rotate refresh token and issue a fresh `access` token |
| `POST` | `/api/v1/auth/logout` | Authenticated | Blacklist `refresh` token (`205 Reset Content`) |
| `GET` | `/api/v1/auth/me` | Authenticated | Return current user profile, preferences, and read-only `platform_role` |
| `PATCH` | `/api/v1/auth/me` | Authenticated | Update `first_name`, `last_name`, `year`, `speciality`, `interests`, `notif_prefs`, `privacy_prefs` (`platform_role` is ignored/read-only) |
| `POST` | `/api/v1/auth/change-password` | Authenticated | Change password (`old_password`, `new_password`) |
| `POST` | `/api/v1/auth/password-reset` | Public (rate-limited) | Email a single-use password reset link (`email`); the token is never returned |
| `POST` | `/api/v1/auth/password-reset/confirm` | Public | Complete reset (`uid`, `token`, `new_password`) |

---

## 2. Clubs, Memberships & Invitations (`clubs`)

| Method | Endpoint | Auth / Role | Description |
|---|---|---|---|
| `GET` | `/api/v1/clubs/` | Public (active only) / Global Admin (all) | Paginated club list; supports `?search=`, `?category=`, `?status=` |
| `POST` | `/api/v1/clubs/` | Global Admin | Create a club (creator becomes President) |
| `GET` | `/api/v1/clubs/{id_or_slug}/` | Public | Club details (accepts UUID or slug such as `bytecraft`), includes `my_role`, `is_following`, `member_count`, `follower_count`, `admins` |
| `PATCH` | `/api/v1/clubs/{id_or_slug}/` | Club Admin / Global Admin | Update club attributes |
| `DELETE` | `/api/v1/clubs/{id_or_slug}/` | Club President / Global Admin | Archive club (`status = archived`, writes audit log) |
| `GET` / `PATCH` / `PUT` | `/api/v1/clubs/{id_or_slug}/page/` | Public (GET) / Club Admin (PATCH) | Read or update club public page (`name`, `tagline`, `description`, `category`, `departments`, `links`, `contact_email`) |
| `POST` / `DELETE` | `/api/v1/clubs/{id_or_slug}/follow/` | Authenticated | Follow or unfollow a club |
| `GET` | `/api/v1/me/follows/` | Authenticated | List active clubs followed by the signed-in user |
| `GET` | `/api/v1/clubs/{id_or_slug}/members/` | Club Member / Global Admin | Paginated active members (`?role=`, `?department=`) |
| `PATCH` | `/api/v1/clubs/{id_or_slug}/members/{membership_id}/` | Club President (`role`) / Club Admin (`department`) | Update member role or department; refuses demoting the last president (`400`) |
| `DELETE` | `/api/v1/clubs/{id_or_slug}/members/{membership_id}/` | Club Admin / President | Remove member; refuses removing the last president (`400`) |
| `GET` / `POST` | `/api/v1/clubs/{id_or_slug}/invitations/` | Club Admin / Global Admin | List (`?status=pending`) or create email invitations (`409` on duplicate pending invite or active member; expires in 7 days) |
| `POST` | `/api/v1/clubs/{id_or_slug}/invitations/{inv_id}/resend/` | Club Admin / Global Admin | Refresh invitation expiry by 7 days |
| `DELETE` | `/api/v1/clubs/{id_or_slug}/invitations/{inv_id}/` | Club Admin / Global Admin | Revoke pending invitation |
| `GET` | `/api/v1/invitations/{token}` | Public | Preview invitation (`club_name`, `club_slug`, `email`, `role`, `department`, `status`, `invited_by_name`, `expires_at`) |
| `POST` | `/api/v1/invitations/{token}/accept` | Authenticated (matching email) | Accept invitation, create membership, auto-follow club, activate `needs_admin → active` if first admin |
| `POST` | `/api/v1/invitations/{token}/decline` | Authenticated (matching email) | Decline pending invitation |
| `GET` | `/api/v1/clubs/{id_or_slug}/stats/` | Club Admin / Global Admin | Club KPIs (members, followers, activities by status, sign-ups, check-ins, attendance rate, department counts, `signups_this_month`, `signups_last_month`, `weekly_signups` for the last 8 weeks) |
| `GET` | `/api/v1/clubs/{id_or_slug}/participation.csv` | Club Admin / Global Admin | Export student participation CSV |
| `GET` | `/api/v1/clubs/{id_or_slug}/attendance.csv` | Club Admin / Global Admin | Export per-activity attendance summary CSV |
| `POST` | `/api/v1/clubs/{id_or_slug}/activities/` | Club Admin / Global Admin | Convenience alias to create a draft activity under this club |

---

## 3. Rooms, Availability & Calendar (`rooms`)

| Method | Endpoint | Auth / Role | Description |
|---|---|---|---|
| `GET` | `/api/v1/rooms/` | Authenticated | List rooms (`?search=`, `?building=`, `?is_active=`) |
| `POST` / `PATCH` / `DELETE` | `/api/v1/rooms/` · `/api/v1/rooms/{id}/` | Global Admin | Manage campus rooms (capacity, buffer, equipment, bookable flag) |
| `GET` | `/api/v1/rooms/{id}/availability/` | Authenticated | Query `?starts_at=ISO&ends_at=ISO&capacity=N&exclude_activity=UUID`. Buffer-aware overlap + blocked period + class booking check. Returns `{ available, conflict_with, alternatives: [up to 3 free slots] }` |
| `GET` | `/api/v1/rooms/calendar/` | Authenticated | Query `?date=YYYY-MM-DD`. Returns all rooms with their `approved`, `held`, and `class_booking` slots + active `blocked_periods` |
| `GET` / `POST` / `PATCH` / `DELETE` | `/api/v1/rooms/blocked-periods/` | Authenticated (GET) / Global Admin (write) | Manage exam periods / holidays blocking room bookings |
| `GET` / `POST` / `PATCH` / `DELETE` | `/api/v1/rooms/class-bookings/` | Authenticated (GET) / Global Admin (write) | Manage university class timetable slots (`status = class_booking`) |

---

## 4. Activities, Registrations, Check-in & Messages (`activities`)

| Method | Endpoint | Auth / Role | Description |
|---|---|---|---|
| `GET` | `/api/v1/activities/` | Public (published/in_progress/completed) / Club Admin (adds own drafts) / Reviewer & Global Admin (all) | Paginated activity list; supports `?search=`, `?club=`, `?club_slug=`, `?status=`, `?activity_type=`, `?free_entry=`, `?from=`, `?to=`, `?ordering=` |
| `POST` | `/api/v1/activities/` | Club Admin / Global Admin | Create draft activity (`club`, `title`, `activity_type`, `description`, `starts_at`, `ends_at`, `room`, `capacity`, `supervisor_name`, `waiting_list_enabled`, `reminder_enabled`, `certificate_enabled`, `open_to`, `signup_question`) |
| `GET` / `PATCH` / `DELETE` | `/api/v1/activities/{id}/` | Public (GET) / Main Admin (full edit, delete draft) / Co-organizer (description & summary only) | Retrieve, edit (notifies registrants if time/room changes on published activity), or delete draft |
| `POST` | `/api/v1/activities/{id}/submit/` | Main Club Admin / Global Admin | Validate rules, check room (returns `409` + 3 alternatives on conflict), hold room booking, transition `draft → approval_pending`, create `ApprovalRequest`, notify reviewers |
| `POST` | `/api/v1/activities/{id}/publish/` | Main Club Admin / Global Admin | Transition `approved → published` (must be before `starts_at`), notify club followers |
| `POST` | `/api/v1/activities/{id}/cancel/` | Main Club Admin / Global Admin | Cancel activity with mandatory `reason`, release room booking, notify all registrants |
| `POST` | `/api/v1/activities/{id}/transitions/` | Main Club Admin / Global Admin | Explicit state-machine transition endpoint `{ "to": "<status>", "reason": "..." }` |
| `POST` | `/api/v1/activities/{id}/organizers/` | Main Club Admin / Global Admin | Add co-organizing club `{ "club": "<uuid>", "can_edit": true, "can_see_list": true }` |
| `DELETE` | `/api/v1/activities/{id}/organizers/{club_id}/` | Main Club Admin / Global Admin | Remove co-organizing club |
| `GET` | `/api/v1/activities/{id}/registrations/` | Organizing Club Admin / Co-organizer / Global Admin | List non-cancelled registrations (includes nested `user` object, `ticket_code`, `status`, `checked_in_at`) |
| `POST` | `/api/v1/activities/{id}/registrations/` | Authenticated | Atomic transactional sign-up (`select_for_update` capacity check): returns `going` with unique `ticket_code` or `waitlist` if full and enabled; emits deduplicated confirmation notification |
| `PATCH` | `/api/v1/activities/{id}/registrations/me/` | Authenticated | Toggle `{ "in_calendar": true | false }` on student's registration |
| `DELETE` | `/api/v1/activities/{id}/registrations/me/` | Authenticated | Cancel student's registration and auto-promote next waitlisted student (with notification) |
| `POST` | `/api/v1/activities/{id}/checkins/` | Organizing Club Admin / Co-organizer / Global Admin | Door check-in `{ "ticket_code" | "user_id", "undo": false }` |
| `GET` | `/api/v1/activities/{id}/registrations.csv` | Organizing Club Admin / Co-organizer / Global Admin | Export activity roster CSV (audited) |
| `GET` / `POST` | `/api/v1/activities/{id}/messages/` | Organizing Club Admin / Co-organizer / Global Admin | Read or broadcast message `{ "text": "..." }` to all `going` registrants |
| `GET` | `/api/v1/me/registrations/` | Authenticated | Student's active (`going` / `waitlist`) registrations |
| `GET` | `/api/v1/me/history/` | Authenticated | Student's completed activity participation history |
| `GET` | `/api/v1/me/history.csv` | Authenticated | Export student's participation history CSV |

---

## 5. Approvals Workflow (`approvals`)

| Method | Endpoint | Auth / Role | Description |
|---|---|---|---|
| `GET` | `/api/v1/approvals/` | Reviewer & Global Admin (all) / Club Admin (own clubs) | Paginated approval requests (`?status=pending\|done\|all`, `?club=`). Each item includes live `checks` (room free, capacity fits, supervisor after 18:00), `activity_description`, and `decision` |
| `GET` | `/api/v1/approvals/{id}/` | Reviewer / Global Admin / Club Admin (own club) | Detailed request including full revision `history_chain` |
| `POST` | `/api/v1/approvals/{id}/decision/` | **Reviewer only** (`403` for Global Admin) | Submit `{ "decision": "approve" \| "request_changes" \| "reject", "comment": "..." }`. Comment is mandatory; `approve` is blocked if any automatic check fails. Confirms or releases room booking |
| `POST` | `/api/v1/approvals/{id}/resubmit/` | Main Club Admin / Global Admin | Apply updates (e.g. `supervisor_name`, room, schedule) and create linked resubmission request |
| `GET` | `/api/v1/approvals/history/` | Reviewer / Global Admin | All decided approval requests |
| `GET` | `/api/v1/approvals/history.csv` | Reviewer / Global Admin | Export approval decision history CSV |

---

## 6. Notifications (`notifications`)

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| `GET` | `/api/v1/me/notifications/` | Authenticated | List user notifications (`?unread=true`) |
| `PATCH` | `/api/v1/me/notifications/{id}/read/` | Authenticated | Mark one notification as read |
| `POST` | `/api/v1/me/notifications/mark-all-read/` | Authenticated | Mark all notifications as read (alias: `/api/v1/me/notifications/read-all/`) |
| `GET` / `PUT` / `PATCH` | `/api/v1/me/notification-prefs/` | Authenticated | Manage `{ changes, reminder, new_from_clubs, email_copies }` |

---

## 7. Global Admin & Audit (`platform_ops`)

| Method | Endpoint | Auth / Role | Description |
|---|---|---|---|
| `GET` | `/api/v1/platform/overview/` | Global Admin | KPIs (clubs, students, reviewers, activities, pending approvals, upcoming blocked periods, recent audit entries) |
| `POST` | `/api/v1/platform/clubs/` | Global Admin | Create club in `needs_admin` status + invite first admins (`name`, `category`, `description`, `admin_emails`) |
| `PATCH` | `/api/v1/platform/clubs/{id}/manage/` | Global Admin | Update club `status` (`active`, `needs_admin`, `suspended`, `archived`) and private `admin_notes` |
| `GET` | `/api/v1/platform/users/` | Global Admin | List all users (`?role=`, `?is_active=`, `?search=`) with club memberships |
| `POST` | `/api/v1/platform/users/reviewers/` | Global Admin | Promote existing user or create a new Reviewer (`email`, optional `first_name`, `last_name`, `password`) |
| `PATCH` | `/api/v1/platform/users/{id}/status/` | Global Admin | Activate/deactivate user or change `platform_role` (cannot self-deactivate) |
| `GET` / `PATCH` | `/api/v1/platform/rules/` | Authenticated (GET) / Global Admin (PATCH) | Read or update singleton platform rules (`supervisor_after`, `review_deadline_days`, `capacity_buffer`, `room_gap_minutes`, `min_notice_days`, `activity_types`, defaults) |
| `GET` | `/api/v1/platform/audit/` | Global Admin | Read-only append-only audit trail (`?category=`, `?entity=`, `?search=`) |
| `GET` | `/api/v1/platform/audit.csv` | Global Admin | Export append-only audit log CSV |
