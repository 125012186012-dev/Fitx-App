# FitX — Premium Fitness Management App

Android-first Flutter application. Phase 10 (current): fitness
intelligence in two layers — deterministic rule-based coaching
(next-session load, progressive overload, trends, recovery, missed
rescheduling, goal/nutrition summaries) plus an optional server-mediated
cloud-AI explainer (aggregate-only context, guarded responses, app fully
functional without it) on top of Phases 1–8. Min SDK 26.
⚠️ Live verification is blocked until the developer completes
`docs/phase-2/SUPABASE_SETUP.md` (hosted dev project + Google OAuth
clients) — without dart-define values the login screen shows an honest
"Backend not configured" state. Migrations (Phase 2 + 3) are
version-controlled but not yet applied to any database.

## Phase status

See `docs/phase-0/` for the approved architecture, database design,
threat model and roadmap, and `docs/phase-1/PHASE_1_REPORT.md` for the
Foundation phase report. Do not start a later phase without an approved
phase report.

## Run (Phase 1)

```powershell
flutter pub get
flutter run
# or, against the available emulator:
flutter emulators --launch Medium_Phone
flutter run
```

No Supabase values are needed for Phase 1: the app starts with safe
defaults when configuration is missing.

> **Windows drive note (this machine):** the project is on `D:` while the
> default pub cache is on `C:`. Kotlin's incremental cache cannot span
> drives ("different roots"), so `android/gradle.properties` sets
> `kotlin.incremental=false`. Equivalently, you can run PowerShell with
> `$env:PUB_CACHE='D:\pub-cache'` before `flutter` commands. Bare
> `gradlew` also needs `JAVA_HOME` (use Android Studio's bundled JBR) —
> `flutter run`/`flutter build` locate it automatically.

## Configuration (environment handling)

Configuration is supplied at build/run time with `--dart-define` —
never committed to source control:

| Define | Meaning | Phase needed from |
|---|---|---|
| `APP_FLAVOR` | `development` (default) or `production` | 1 (defaults), 2+ for real values |
| `SUPABASE_URL` | Project URL (https) | 2 |
| `SUPABASE_ANON_KEY` | Publishable anon key for the matching Supabase project (dev/test vs production) | 2 |
| `GOOGLE_WEB_CLIENT_ID` | Web OAuth client ID for native Google Sign-In (`*.apps.googleusercontent.com`); secret lives only in Supabase dashboard | 2 |

Recommended: one local, git-ignored file for every build type.

```powershell
Copy-Item .dart_defines.example.json .dart_defines.json
# fill in the real values (see below), then:
.\scripts\run_debug.ps1 -DeviceId <device-id>   # debug on device/emulator
.\scripts\build_release.ps1                     # signed release APK -> D:\FitX\Release\FitX-Release.apk
```

- Both scripts (and `.vscode/launch.json`) pass the same
  `--dart-define-from-file=.dart_defines.json`, so debug, release, device
  runs and the final APK share one configuration source.
- `scripts/Common-Defines.ps1` refuses to build when a value is missing,
  still a placeholder, the URL is not https, the Google client id is
  malformed, or the Supabase key has the `service_role` role.
- If PowerShell blocks scripts on your machine, run them with:
  `powershell -ExecutionPolicy Bypass -File .\scripts\run_debug.ps1`
- Equivalent manual form:
  `flutter run --dart-define-from-file=.dart_defines.json`

Where to obtain the values:

| Value | Where |
|---|---|
| `SUPABASE_URL` / `SUPABASE_ANON_KEY` | Supabase dashboard → your project → Project Settings → API (URL + anon/publishable key). Create the dev project first (`docs/phase-2/SUPABASE_SETUP.md`). |
| `GOOGLE_WEB_CLIENT_ID` | Google Cloud Console → Credentials → OAuth client (Web application). Register the Android client for `in.fitx.app` with your signing SHA-1 as described in `docs/phase-2/SUPABASE_SETUP.md`. |

Database (development project only; see `docs/phase-2/SUPABASE_SETUP.md`):

```powershell
supabase.cmd link --project-ref <DEV_PROJECT_REF>
supabase.cmd db push            # applies supabase/migrations/*
supabase.cmd functions deploy delete-account
```

Rules:

- The **service-role key must never** be passed to, or included in, the
  app. It lives only in server-side/CI secrets.
- Local env files (`.env`, `*.local`, secret-named files, keystores,
  `google-services.json`) are excluded by `.gitignore`.
- `AppConfig` validation reports missing/invalid settings **by name
  only**; values are never logged (`AppConfig.toString()` redacts by
  design, and `AppLogger` redacts credential-shaped text).

## Quality gates (run every phase)

```powershell
dart format .
flutter analyze
flutter test
flutter build apk --debug   # Android toolchain smoke check
```

## Structure (Phase 1)

```text
lib/
  main.dart                  bootstrap (config + persisted theme preload)
  app/                       MaterialApp.router, go_router shell, theme
    theme/                   design tokens, dark/light themes, controller
  core/
    config/                  AppConfig (--dart-define, validated)
    errors/                  AppFailure taxonomy
    logging/                 redacting AppLogger
    widgets/                 buttons, cards, inputs, dialogs, states
  features/
    auth/                      Google sign-in (login, session, logout)
    profile/                   onboarding, profile edit, account deletion
    train/                     plans, exercise library, active workout, history
    analytics/                 pure calculation engine (volume, Epley 1RM, PRs)
    nutrition/                 food library, diary, water, targets + estimator
    body_progress/             measurements, goals, private photos, reminders
    dashboard/                 Home assembly from cached feature providers
    notifications/             settings, schedule planner, advisor, tokens
    health_connect/            consent, sync service, gateway, imported data
    intelligence/              Layer-1 coach engine + Layer-2 AI explainer
    progress/                  training dashboard (charts, records, comparisons)
    home/ community/           (placeholder screens)
supabase/
  migrations/                version-controlled SQL (profiles/goals; workouts/RLS/RPCs)
  functions/delete-account/  server-side account deletion (deploy: dev first)
test/                        unit + widget tests (incl. negative cases)
docs/phase-0/                architecture / data / security / roadmap
docs/phase-1/                phase report
docs/phase-2/                setup steps, deletion workflow, phase report
```
