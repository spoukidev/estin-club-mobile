# Contributing to ClubHub Mobile

Thank you for contributing to **ClubHub Mobile**! Keep changes small, reviewable, and linked to a Mobile backlog item (`MOB-US-xx` / `MOB-EN-xx`).

## Branching

- Never push directly to `main` once Sprint M1 starts — open a Pull Request.
- Branch naming:
  - `feat/mobile-core-<topic>` (Kader)
  - `feat/mobile-student-<topic>` (Massi)
  - `feat/mobile-admin-<topic>` (Kader)
  - `feat/mobile-reviewer-<topic>` (Spouki)
  - `feat/mobile-offline-<topic>` (Haroun)
  - `feat/mobile-teamfinder-<topic>` (Spouki / Massi)
  - `ci/android-<topic>` · `test/mobile-<topic>` · `docs/<topic>`

## Commit Messages (Conventional Commits)

- `feat(discover): add search bar and filter chips`
- `fix(auth): synchronize concurrent JWT refresh calls`
- `docs(ui): update Team Finder Figma node IDs`
- `test(ticket): verify offline QR cache in Room`

## Pull Request Checklist

- Matches the [Figma Mobile file](https://www.figma.com/design/L2z5ab5Xzm7IBbbj5Ksoxy) tokens & `358dp` layout rhythm
- Handles **Loading / Success / Empty / Error / Offline** states
- Minimum `48 × 48 dp` touch targets and `contentDescription` on interactive icons
- No secrets, keystores, or `local.properties` committed
