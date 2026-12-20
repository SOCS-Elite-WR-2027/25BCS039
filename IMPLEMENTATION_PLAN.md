# KidFin — Implementation Plan

## 1. Goal

- **Application Name:** KidFin
- **Package ID:** `com.example.kidfin`
- **Working Folder:** `Source-Code/` (all `flutter` commands run from here)
- **Statement:** A financial-literacy app that teaches children how money works through a virtual pocket-money simulator. Kids earn coins for chores, decide between saving and spending, set goals like a bicycle, and watch how interest grows, with parents able to match their savings.
- **Outcome:** Children understand how money works by earning, saving, and spending virtual pocket money. Goals and visible interest growth build good financial habits early.

---

## 2. Screens & Bottom Navigation

### Bottom Navigation (`NavigationBar`, 5 destinations)
1. **Home** — Dashboard showing total coins, Spend vs. Savings split, active top goal (e.g., Bicycle), quick interest/match snapshot, and recent transactions.
2. **Chores** — Interactive chore board where kids mark chores done, add custom chores, and choose how to split earned coins between Spend and Savings (or submit for parent approval).
3. **Goals** — Savings goal tracker (seeded with a Bicycle goal), progress indicators, create/edit/delete goals, contribute coins from Savings or Spend, and goal-reached celebration.
4. **Spend** — Virtual pocket shop & expense tracker where kids spend from their Spend wallet, log wants, and see an opportunity-cost nudge (e.g., how much of their Bicycle goal the purchase equals).
5. **Grow** — Interest & Parent Match Lab featuring current savings, weekly interest rate, parent match ratio, a custom-painted growth chart (principal + interest + match), and a "Simulate Next Week" control so kids can immediately watch compounding work.

### Secondary Routes (pushed from AppBar)
- **Parent Mode** — Accessed via a lock icon in the AppBar behind a simple local PIN gate (default demo PIN `1234`, no online account required). Parents can approve/reject pending chores, trigger weekly allowance, configure interest rate & savings-match percentage, toggle auto-approve chores, and reset demo data.
- **Settings** — Kid display name, theme preference (`System` / `Light` / `Dark`), coin display preference, and app/storage info.

---

## 3. Data Model & Offline-First Persistence

- **Architecture:** Offline-first, single-source-of-truth `ChangeNotifier` controller (`KidFinController`) backed by an abstract `StorageService`.
- **Storage Package:** `shared_preferences` storing a versioned JSON snapshot locally (no network, no login, no secrets).
- **Testability:** An `InMemoryStorageService` implementation supports fast, deterministic unit and widget tests without platform channels.
- **Core Models (`lib/models/`):**
  - `KidProfile` — `name`, `spendCoins`, `savingsCoins`, `lastSimulatedWeek`, `totalInterestEarned`, `totalParentMatchEarned`
  - `Chore` — `id`, `title`, `rewardCoins`, `category`, `status` (`todo`, `pendingApproval`, `completed`), `createdAt`, `completedAt`
  - `SavingsGoal` — `id`, `title`, `targetCoins`, `savedCoins`, `iconKey`, `isCompleted`, `createdAt`
  - `ShopItem` — `id`, `title`, `costCoins`, `iconKey`, `category`, `isCustom`
  - `WalletTransaction` — `id`, `type` (`earn`, `spend`, `save`, `goalContribution`, `interest`, `parentMatch`, `allowance`), `amount`, `title`, `note`, `timestamp`
  - `ParentSettings` — `pin`, `requireChoreApproval`, `weeklyAllowance`, `weeklyInterestPercent`, `parentMatchPercent`, `themeMode`
  - `AppSnapshot` — schema version + all collections above with `toJson()` / `fromJson()`
- **Seed Data (first launch only):**
  - Starter profile (`Alex`, 40 Spend coins, 60 Savings coins)
  - 5 chores (Make bed, Tidy toys, Read 20 mins, Help set table, Water plants)
  - 2 goals (`Bicycle` — 500 coins with 60 saved; `Art Kit` — 120 coins)
  - 6 virtual shop items (Sticker Pack, Ice Cream Treat, Comic Book, Board Game Night, Soccer Ball, Toy Robot)
  - Initial transaction history so Home and Grow feel meaningful on first open

---

## 4. Theme & Folder Structure

### Material 3 Theme (Light + Dark)
- `useMaterial3: true` with `ColorScheme.fromSeed`
- **Primary:** Emerald/Teal (`#0F9D7A`) — growth, saving, trust
- **Secondary:** Warm Coin Gold (`#F4A900`) — coins, chores, rewards
- **Tertiary:** Friendly Coral (`#E86A4A`) — spending nudges, wants
- Rounded cards (`16–20dp`), accessible contrast, generous tap targets (`>= 48dp`), system fonts (offline-safe).
- Zero heavy chart dependencies: progress rings and growth charts use Flutter's built-in `CustomPainter`.

### Folder-by-Folder `lib/` Structure
```text
Source-Code/
  lib/
    main.dart                       # App entry point, storage bootstrap, theme wiring
    app.dart                        # MaterialApp + NavigationBar shell
    core/
      app_theme.dart                # Material 3 light & dark ThemeData
      constants.dart                # Default PIN, seed constants, coin formatting helpers
    models/
      app_snapshot.dart             # Versioned root state snapshot
      chore.dart                    # Chore model & status enum
      kid_profile.dart              # Kid balance & totals
      parent_settings.dart          # Interest, match %, allowance, PIN, theme mode
      savings_goal.dart             # Goal model & progress helpers
      shop_item.dart                # Virtual shop item model
      wallet_transaction.dart       # Transaction model & type enum
    data/
      storage_service.dart          # Abstract StorageService + SharedPrefs & InMemory impls
      seed_data.dart                # Kid-friendly initial demo data
    state/
      kidfin_controller.dart        # Business logic (earn, split, spend, goals, interest, match, parent actions)
    screens/
      home_screen.dart              # Dashboard
      chores_screen.dart            # Chore board & add-chore sheet
      goals_screen.dart             # Savings goals & contribute flow
      spend_screen.dart             # Virtual shop & opportunity-cost dialog
      grow_screen.dart              # Interest + parent match lab & simulation
      parent_mode_screen.dart       # PIN-gated parent controls & approvals
      settings_screen.dart          # Profile, theme toggle, info
    widgets/
      balance_card.dart             # Total/Spend/Save summary card
      coin_badge.dart               # Reusable coin icon + formatted amount pill
      growth_chart.dart             # CustomPainter stacked bar/line chart (principal, interest, match)
      goal_progress_card.dart       # Reusable goal card with linear/ring progress
      split_coins_sheet.dart        # Bottom sheet to split earned coins between Spend & Savings
      transaction_tile.dart         # Formatted ledger row
      empty_state.dart              # Friendly empty-state placeholder
  test/
    kidfin_controller_test.dart     # Unit tests for chores, split, spend, goals, interest, match
    widget_test.dart                # Navigation smoke tests & key UI flows
```

### Dependencies (`pubspec.yaml`)
- `flutter` (SDK)
- `shared_preferences` (offline local persistence)
- Dev: `flutter_test`, `flutter_lints`

---

## 5. Milestones (M1 – M6)

| Milestone | Scope / Deliverable | Screenshot |
| --- | --- | --- |
| **M1** | App skeleton, Material 3 light/dark theme, models, `StorageService`, `SeedData`, `KidFinController`, bottom navigation shell, and **Home Dashboard** | `assets/screenshots/01-dashboard.png` |
| **M2** | **Chores** screen: chore list, add custom chore, complete chore, earn-vs-save split bottom sheet (and pending parent approval flow) | `assets/screenshots/02-chores.png` |
| **M3** | **Goals** screen: Bicycle & custom goals, add/delete goal, contribute coins from Spend/Savings, progress indicators, goal-reached celebration | `assets/screenshots/03-goals.png` |
| **M4** | **Spend** screen: virtual pocket shop, buy confirmation with opportunity-cost comparison against top goal, custom expense logging, transaction history | `assets/screenshots/04-spend.png` |
| **M5** | **Grow** screen: savings interest & parent match summary, custom-painted growth projection chart, "Simulate Next Week" button showing compounding + parent match | `assets/screenshots/05-grow.png` |
| **M6** | **Parent Mode & Settings**: PIN gate (`1234`), approve/reject chores, adjust interest % & parent match %, grant weekly allowance, theme toggle, reset demo data, and full unit/widget test suite | `assets/screenshots/06-parent-mode.png` |

---

## 6. Commit & Screenshot Cadence

Using the two-commit progression workflow (`commit-progression-changelog-builder`: primary commit + `docs(changelog): record progression for <hash>`):
- Step 1 (Audit baseline): 2 commits
- Step 2 (`IMPLEMENTATION_PLAN.md`): 2 commits
- Step 3 (Project scaffold + first push): 2 commits
- Milestones M1 – M6: 12 commits (2 per milestone, each referencing its screenshot)
- Step 5 (Final verification & release artifacts): 2 commits
- **Total target:** 20 commits and 6 real Chrome screenshots (`01`–`06`).

---

## 7. Verification at Each Milestone

1. `flutter analyze` → 0 errors
2. `flutter test` → all unit and widget tests pass
3. Run app on Chrome: `flutter run -d chrome --web-port=8080`
4. Capture real screenshot to `assets/screenshots/NN-short-name.png` and reference it in `CHANGELOG.md`
5. Final release step (Step 5): `flutter build apk --release` and `flutter build appbundle --release`, copy to `apk/kidfin-1.0.0.apk` and `apk/kidfin-1.0.0.aab` (untracked in git), and run `setup\keylogger\Windows\check.ps1`.

---

## 8. Risks & Open Questions

1. **Missing toolchain (BLOCKER for build/run/test/screenshots):**
   - `flutter` and `adb` (Android SDK) are **not installed or not on `PATH`** on this machine.
   - `opencode` CLI is also not installed globally (only `test-application/opencode.json` exists).
   - Without Flutter, `flutter create`, `flutter analyze`, `flutter test`, Chrome screenshots, and APK/AAB builds **cannot run** until Flutter (and Android SDK for APK/AAB) is installed and added to `PATH`.
2. **Repository layout mismatch (needs confirmation before Step 3):**
   - Workspace root `c:\Users\User\Desktop\mobile - application` is an empty `master` repo whose `origin` is `https://github.com/SOCS-Elite-WR-2027/25BCS039.git`.
   - The template files (`Source-Code/`, `apk/`, `assets/`, `setup/`, `opencode.json`, `CHANGELOG.md`, `PROMPT.md`) currently sit inside the nested repo `test-application/`, whose `origin` is `https://github.com/SOCS-Elite-WR-2027/Common-Template.git`.
   - **Recommended:** Copy the template files (excluding `test-application/.git`) into the workspace root so `Source-Code/`, `setup/`, `assets/`, `apk/`, `opencode.json`, and `CHANGELOG.md` belong directly to `25BCS039`. Confirm before we move/copy anything.
3. **Commit checkpoint workflow vs. `setup/AGENTS.md`:**
   - The repo currently has no `setup/` at the root until the template layout is resolved. Confirm where commits should go (`25BCS039` root repo).
4. **Parent Mode default PIN:**
   - Planned default demo PIN is `1234` (changeable inside Parent Mode, stored locally only — clearly not production security, meant for classroom/demo use).
5. **Interest & Match rules:**
   - Planned formula per simulated week: `interest = round(savingsCoins * weeklyInterestPercent / 100)` (e.g., default 5%/week so kids actually *see* growth in demos) and `parentMatch = round(newSavingsSavedThisPeriod * parentMatchPercent / 100)` (default 50% match on new savings/goal deposits). Confirm if you prefer a different default rate or monthly compounding.
