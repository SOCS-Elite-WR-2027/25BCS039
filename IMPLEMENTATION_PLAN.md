# KidFin — Implementation Plan

## 1. Goal

Restated from the problem statement and desired outcome:

- **Application Name**: KidFin (`kidfin`, Android package `com.example.kidfin`)
- **Purpose**: A friendly, offline-first virtual pocket-money simulator that teaches children how money works. Kids earn virtual coins by completing chores, decide between saving and spending, set savings goals (such as a bicycle), and watch compound interest grow—while parents can configure matching contributions for savings.
- **Outcome**: Children build good financial habits early through tangible earning, saving, spending, goal-tracking, and visible interest growth—with no account or login required.

---

## 2. Screens & Bottom Navigation

Bottom navigation uses a Material 3 `NavigationBar` with 5 destinations:

1. **Home** (`DashboardScreen`) — Shows Wallet (spending) and Savings Jar balances, quick totals (earned, interest, parent match), featured savings goal progress, "Simulate +1 Week" interest trigger, and recent activity.
2. **Chores** (`ChoresScreen`) — Lists available and completed chores with coin rewards, lets kids mark chores done (instant earn or pending parent approval), and lets families add or edit chores.
3. **Goals** (`GoalsScreen`) — Displays savings goals (pre-seeded with Bicycle, LEGO Set, and Book Bundle), progress bars, estimated time to reach with interest, Wallet-to-Savings transfers, and create/edit/delete goal forms.
4. **Spend** (`SpendScreen`) — Presents a virtual shop of treats, toys, games, and gifts plus custom spending, featuring a "Buy Now vs. Save Instead" dialog that previews how much those coins would grow with interest and parent match.
5. **Parent** (`ParentScreen`) — Behind a simple math-challenge Parent Gate, lets parents set the savings match percentage, adjust interest rate, approve pending chores, grant a manual bonus/match, fast-forward time for lessons, or reset demo data.

Secondary pushed routes:

- **Activity & Growth** (`ActivityScreen`) — Full filterable transaction ledger (Earn, Save, Spend, Interest, Match) and a `CustomPainter` stacked/line growth chart comparing deposits, parent matches, and interest.
- **Settings** (`SettingsScreen`) — Accessible from the Home AppBar; manages Light/Dark/System theme mode, child display name, avatar badge color, parent gate toggle, and demo data reset.

---

## 3. Data Model & Offline-First Persistence

All state stays strictly on-device with no login, backend, or network calls.

- **Persistence library**: `shared_preferences` storing a single versioned JSON snapshot (`kidfin_state_v1`). Works identically on Android and Web (Chrome) without native SQLite setup issues.
- **State management**: `KidFinController` (extends `ChangeNotifier`) backed by an abstract `StorageService` so unit and widget tests can swap in an in-memory store.
- **Core entities**:
  - `Chore`: `id`, `title`, `description`, `rewardCoins`, `category`, `isRecurring`, `status` (`todo` | `pendingApproval` | `completed`), `completedAt`
  - `SavingsGoal`: `id`, `title`, `targetCoins`, `savedCoins`, `iconKey`, `colorHex`, `createdAt`, `completedAt`
  - `SpendItem`: `id`, `title`, `category`, `priceCoins`, `iconKey`, `isCustom`
  - `TransactionEntry`: `id`, `type` (`earn` | `save` | `withdraw` | `spend` | `interest` | `match` | `bonus`), `amountCoins`, `title`, `timestamp`, `note`, `goalId`
  - `ParentSettings`: `childName`, `interestRatePercent` (default `5.0%` per simulated week), `matchRatePercent` (default `50%` of savings deposits), `requireChoreApproval` (default `false`), `parentGateEnabled` (default `true`), `themeMode` (`system` | `light` | `dark`), `simulatedDay`
  - `KidFinState`: `schemaVersion`, `walletCoins`, `savingsCoins`, `chores`, `goals`, `spendItems`, `transactions`, `settings`, `growthSnapshots` (periodic totals of principal, match, and interest for charting)
- **Pure calculation layer** (`FinanceEngine`):
  - Computes parent match on transfers into savings (`floor(deposit * matchRate / 100)`)
  - Computes compound interest per simulated week on Savings Jar + goal balances
  - Projects future value for "Buy vs. Save" decisions and goal ETA
  - Maintains deterministic rounding in integer coins (no floating-point drift in displayed balances)

---

## 4. Theme & Folder-by-Folder `lib/` Structure

### Theme (Material 3, Light + Dark)
- **Color Palette**: Playful, high-contrast `ColorScheme.fromSeed` built around:
  - Primary: Emerald / Teal (`#0D9488`) — growth, savings, calm trust
  - Secondary: Warm Gold / Amber (`#F59E0B`) — coins, rewards, celebrations
  - Tertiary: Coral / Orange (`#F97316`) — goals, highlights, "Save vs Spend" prompts
- **Typography & Shapes**: Large tabular numbers for coin balances, rounded cards (`20px` radius), pill buttons, generous tap targets (≥48dp) for young users.
- **Dark Mode**: Dedicated dark `ColorScheme` with balanced surface elevation and readable coin badges.

### `Source-Code/lib/` Layout
```text
Source-Code/lib/
├── main.dart                         # Entry point: initialize storage, load state, run app
├── app/
│   ├── app.dart                      # KidFinApp (MaterialApp, theme mode, NavigationBar shell)
│   ├── theme.dart                    # Material 3 light & dark ThemeData + semantic coin colors
│   └── routes.dart                   # Route constants & navigation helpers
├── models/
│   ├── chore.dart                    # Chore entity + JSON serialization
│   ├── goal.dart                     # SavingsGoal entity + JSON serialization
│   ├── spend_item.dart               # Virtual shop item + JSON serialization
│   ├── transaction_entry.dart        # Ledger entry + TransactionType enum
│   ├── parent_settings.dart          # Match rate, interest rate, theme & gate settings
│   └── kid_fin_state.dart            # Aggregate state, growth snapshots, seeded demo data
├── services/
│   ├── storage_service.dart          # Abstract StorageService + SharedPreferencesStorage
│   └── finance_engine.dart           # Pure logic: interest, match, projections, ETA
├── state/
│   └── kid_fin_controller.dart       # ChangeNotifier coordinating actions & auto-save
├── screens/
│   ├── dashboard_screen.dart         # Home tab: balances, featured goal, quick simulation
│   ├── chores_screen.dart            # Chores tab: earn coins, filter, add/edit chores
│   ├── goals_screen.dart             # Goals tab: track progress, allocate savings, create goal
│   ├── spend_screen.dart             # Spend tab: shop items, custom spend, Buy vs Save prompt
│   ├── parent_screen.dart            # Parent tab: gated controls, match/interest, approvals
│   ├── activity_screen.dart          # Pushed screen: ledger filters & growth chart
│   └── settings_screen.dart          # Pushed screen: theme mode, profile, reset demo data
└── widgets/
    ├── coin_badge.dart               # Coin icon + formatted integer amount chip
    ├── balance_card.dart             # Wallet / Savings Jar overview card
    ├── goal_progress_card.dart       # Goal progress bar, saved/target, projected ETA
    ├── growth_chart.dart             # CustomPainter chart (principal, match, interest)
    ├── transaction_tile.dart         # Styled ledger entry row
    ├── parent_gate_dialog.dart       # Simple math check dialog for Parent tab
    └── empty_state.dart              # Friendly reusable empty-list card
```

### Tests Layout
```text
Source-Code/test/
├── finance_engine_test.dart          # Unit tests: compounding, match, ETA, rounding
├── kid_fin_controller_test.dart      # State & persistence tests with in-memory storage
└── widget_test.dart                  # Navigation, core flows, light/dark rendering
```

---

## 5. Milestones (M1 – M6)

Each milestone is a single, working, commit-ready increment verified with `flutter analyze` and `flutter test`, plus a Chrome screenshot saved to `assets/screenshots/`.

| Milestone | Scope / What It Delivers | Screenshot | Verification |
| :--- | :--- | :--- | :--- |
| **M1** | Material 3 light/dark theme, models, `StorageService`, `FinanceEngine`, `KidFinController`, seeded data, 5-tab `NavigationBar` shell, and **Home Dashboard** (`DashboardScreen`) | `assets/screenshots/01-dashboard.png` | `flutter analyze` (0 errors), `flutter test` (engine + smoke test) |
| **M2** | **Chores & Earning**: `ChoresScreen` with category chips, complete/claim flow, optional parent-approval pending state, add/edit/delete chore dialog, coin feedback | `assets/screenshots/02-chores.png` | `flutter analyze` (0 errors), `flutter test` (chore earn + approval tests) |
| **M3** | **Savings & Goals**: `GoalsScreen`, Wallet ↔ Savings Jar transfers, automatic parent matching on deposits, goal allocation, create/edit/delete goals (Bicycle, etc.), completion banner | `assets/screenshots/03-goals.png` | `flutter analyze` (0 errors), `flutter test` (goal + match tests) |
| **M4** | **Spending & "Buy vs. Save"**: `SpendScreen` virtual shop, custom spend entry, reflection dialog showing projected future value with interest & parent match before buying | `assets/screenshots/04-spend.png` | `flutter analyze` (0 errors), `flutter test` (spend + insufficient-funds tests) |
| **M5** | **Interest Growth & Activity**: Week/month simulation action, compounding payouts, `ActivityScreen` with filterable ledger and `CustomPainter` growth chart (deposits vs. match vs. interest) | `assets/screenshots/05-activity.png` | `flutter analyze` (0 errors), `flutter test` (compounding + chart smoke test) |
| **M6** | **Parent Controls, Settings & Polish**: `ParentScreen` behind `ParentGateDialog`, match/interest rate controls, chore approval queue, manual bonus, `SettingsScreen` (theme toggle, child profile, reset), dark-mode pass & full tests | `assets/screenshots/06-parent-settings.png` | `flutter analyze` (0 errors), `flutter test` (full suite) |

---

## 6. Commit Checkpoint Plan

Per the two-commit workflow (primary change + separate `docs(changelog): record progression for <hash>`), target progression:

| Checkpoint | Commits |
| :--- | :--- |
| Step 1 — Audit baseline (optional, if changes exist) | 0–2 |
| Step 2 — `IMPLEMENTATION_PLAN.md` | 2 |
| Step 3 — Flutter scaffold & `lib/` skeleton | 2 |
| M1 … M6 (6 milestones) | 12 |
| Step 5 — Final verification & release report | 2 |
| **Total** | **18–20** (no empty/padded commits) |

---

## 7. Verification Strategy

At every milestone:
1. Run `flutter analyze` from `Source-Code/` → must report **0 errors** (aim for 0 warnings/infos).
2. Run `flutter test` from `Source-Code/` → all unit and widget tests must pass.
3. Run `flutter run -d chrome --web-port=8080` and capture a real screenshot to `assets/screenshots/NN-short-name.png`. If capture fails, record `"screenshot not captured"` honestly.
4. Present changed files and wait for user approval before staging, committing (2 commits via `commit-progression-changelog-builder`), and pushing.

---

## 8. Risks & Open Questions

1. **Nested repository root**: The workspace root (`mobile-application/`) is an empty Git repo (`master`, no remote), while the cloned template lives in `test-application/` (`main`, tracking `https://github.com/SOCS-Elite-WR-2027/Common-Template.git`). Before committing or pushing, confirm whether `test-application/` should be the working repo root and provide your own repository URL for `origin` (to avoid pushing to `Common-Template.git`).
2. **Android SDK / `adb` missing**: `adb` is not in `PATH`, `ANDROID_HOME` / `ANDROID_SDK_ROOT` are unset, and `%LOCALAPPDATA%\Android\Sdk\platform-tools\adb.exe` does not exist. Web (Chrome) works for development and screenshots, but building `.apk` / `.aab` in Step 5 will require Android SDK (and JDK) installed and configured.
3. **Keylogger check**: `setup/keylogger/Windows/check.ps1` has not been run yet; status will be checked in Step 5 (or earlier if requested).
4. **OpenCode PowerShell shim**: `opencode.ps1` is blocked by execution policy; use `opencode.cmd` (`v2.6.6`). Also no global `~/.config/opencode/opencode.json` or `auth.json` was found.
5. **Default interest pacing**: Using simulated weeks (default `5%` weekly interest, `50%` parent savings match, adjustable by parents) makes compounding immediately understandable for kids instead of waiting weeks in real time.
6. **Screenshot capture**: On Windows, `CopyFromScreen` captures the full primary display, so Chrome should be maximized and focused before each capture.
