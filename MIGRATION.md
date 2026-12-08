# Privacy site migration guide

All apps must point to the consolidated pages published from this repository. This file explains how the migration works, its current status, and how to review it, so the same explanation does not have to be repeated.

## How it works

- This repository is the single privacy site, published by GitHub Pages from `main` at `https://steveazul87.github.io/app-privacy/`.
- Each app has one folder here: `petguardian/`, `festivos-colombia/`, `festivos-latam/`, `mi-registro-salud/`, `pico-y-placa/`, `simulador-creditos-colombia/`.
- The old per-app sites stay live as a fallback until the migration is verified for that app. Never delete or publish over them while store listings still reference them.
- The migration has three levels per app, in order:
  1. In-app privacy link points to the new page (committed on 2026-11-24 in four apps).
  2. A released build carrying that link is live in the stores.
  3. Store listing URLs (App Store Connect and Play Console privacy + support) updated and verified.
- Only after level 3 can the old site of that app be retired. Retiring has extra dependencies (see constraints below).

## App mapping

| App (repo dir) | New page | Old site(s) | In-app link in code |
|---|---|---|---|
| PetGuardian | `/app-privacy/petguardian/` | `petguardian-privacy` | `lib/widgets/privacy_policy_link.dart` |
| Mis Festivos Colombia (`mis_festivos_colombia`) | `/app-privacy/festivos-colombia/` | `festivos-colombia-privacy` | `lib/ui/home_screen.dart` |
| Festivos Iberoamérica (`festivos_iberoamerica`) | `/app-privacy/festivos-latam/` | `festivos-latam-privacy` | `lib/ui/home_screen.dart` |
| Mi Registro Salud (`mi_registro_salud`) | `/app-privacy/mi-registro-salud/` | none (new app) | none yet |
| Pico y Placa (`pico_y_placa_colombia`) | `/app-privacy/pico-y-placa/` | `pico-placa-privacy` | none yet, no privacy link in the app |
| Cuentas Claras (`simulador_creditos_colombia`) | `/app-privacy/simulador-creditos-colombia/` | none (new app, first release carries the link) | `lib/ui/simulator_screen.dart` |

## Status (2026-11-28)

| App | Level 1 (code) | Level 2 (released build) | Level 3 (store listing) |
|---|---|---|---|
| PetGuardian | Done (2026-11-24) | Pending: v1.0.0 released 2026-11-18, before the change | Pending: listing uses `petguardian-privacy`; verify after the current App Store review |
| Mis Festivos Colombia | Done (2026-11-24) | Pending: v1.3.0 released 2026-11-19 | Pending: docs record the new URL, verification in stores outstanding |
| Festivos Iberoamérica | Done (CHANGELOG 1.1.3) | Pending: latest tag is v1.1.2 (2026-11-24); 1.1.3 has no release yet | Pending: listing still documents the old URLs |
| Pico y Placa | Not started: no privacy link in the app | Not applicable yet | Pending: listing uses `pico-placa-privacy` |
| Cuentas Claras | Done (2026-11-24) | Pending: no releases yet | Pending: first publication will carry the new link |

## How to review

Run from any directory; replace `<app>` with the page folder and `<repo>` with the GitHub repo name.

1. Consolidated page live (expect `200` for all five folders):
   `curl -s -o /dev/null -w "%{http_code}\n" https://steveazul87.github.io/app-privacy/<app>/`
2. In-app link updated (expect the `app-privacy` URL in output):
   `rg -n "github.io" <local-app-dir>/lib`
3. Link commit date (all four were 2026-11-24):
   `git -C <local-app-dir> log --oneline --format="%h %ad %s" --date=short -S "app-privacy" -- lib`
4. Released build includes the link: the latest release date from
   `gh release list -R steveazul87/<repo>` must be AFTER the commit date from step 3.
5. Store listings (manual step, no API here): check privacy and support URL fields in App Store Connect and Play Console, and keep the app's `docs/store/` notes (store listing, submission guides) in sync with what the stores show.
6. Old sites still live while pending (expect `200`):
   `https://steveazul87.github.io/petguardian-privacy/`, `festivos-colombia-privacy/`, `festivos-latam-privacy/`, `pico-placa-privacy/`

## Constraints before retiring old sites

The old sites serve content beyond the policy page. Do not retire them until each dependency is migrated:

- `petguardian-privacy` hosts the Supabase email-confirmation page (`confirm-email.html`) referenced by PetGuardian's auth Site URL.
- `festivos-latam-privacy` hosts `app-ads.txt` and support/marketing pages used by the Festivos Iberoamérica listing.
- `steveazul87.github.io` hosts the root `app-ads.txt` used for AdMob verification by several apps.

## Keeping this file true

Update the Status table whenever a level completes for an app, and note the release or listing that closed it. The per-app `AGENTS.md` pending-privacy TODOs reference this same migration.
