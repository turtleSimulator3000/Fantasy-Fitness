# Fantasy Fitness

**Fantasy Fitness** is an iOS fitness RPG that turns real workouts, nutrition, sleep, and cardio into character progression. Train as a Warrior, Ranger, Monk, or Paladin, complete daily and weekly quests, earn loot, tackle dungeons, and work toward guild ranks.

Built with SwiftUI, SwiftData, HealthKit, and Supabase, the app is designed offline-first: activity logged at the gym remains on the device and syncs when a connection is available.

## Highlights

- Create a routine and log strength or cardio workouts
- Complete automatically generated daily, weekly, and story quests
- Gain XP and stats only through real activity and server-validated rewards
- Manage Energy, equipment, inventory, and character appearance
- Fight dungeon bosses with a timing-based battle system
- Build recipes and log meals using USDA food data
- Check in sleep and import supported activity summaries through HealthKit
- Work offline with retry-safe synchronization
- Use Supabase Auth, PostgreSQL row-level security, and server-side game rules

## Tech stack

- **App:** SwiftUI, Swift 5.10+, Xcode
- **Local data:** SwiftData
- **Device integration:** HealthKit
- **Backend:** Supabase — Auth, PostgreSQL, Row-Level Security, Storage, Realtime
- **Backend functions:** PostgreSQL RPC functions and Deno Edge Functions
- **Swift dependency:** `supabase-swift`

## Repository layout

```text
Fantasy Fitness/
├── Models/        Game and persisted app models
├── Views/         Feature-based SwiftUI screens
│   ├── GuildHall/
│   ├── QuestBoard/
│   ├── Workout/
│   ├── Character/
│   ├── Dungeons/
│   ├── Tavern/
│   ├── RankExam/
│   └── Onboarding/
├── Services/      Store, sync, local storage, HealthKit, and Supabase clients
├── Components/    Reusable UI components
├── Theme/         Fonts and visual tokens
└── Resources/     Bundled app resources

supabase/
├── migrations/    PostgreSQL schema, policies, RPCs, and seed data
└── functions/     Edge Functions and shared Deno code

docs/
└── character-art.md Character rendering and art guidance

Secrets.example.plist Example Supabase configuration template
```

## Requirements

- macOS with Xcode 26 or newer
- iOS Simulator or a physical iOS 26+ device
- A Supabase project
- Optional: a USDA FoodData Central API key for food search
- Optional: Apple Developer configuration for Sign in with Apple

## Setup

### 1. Open the app

```bash
git clone https://github.com/turtleSimulator3000/Fantasy-Fitness.git
cd Fantasy-Fitness
open "Fantasy Fitness.xcodeproj"
```

Xcode should resolve the `supabase-swift` package automatically.

### 2. Configure Supabase

Create a project at [supabase.com](https://supabase.com), then apply the SQL files in `supabase/migrations/` in filename order. You can use the Supabase SQL editor or link a local Supabase project:

```bash
supabase link --project-ref YOUR_PROJECT_REF
supabase db push
```

Choose one migration workflow and keep it consistent. Do not assign identical numeric prefixes to different migration files.

### 3. Add app secrets

Copy the example configuration:

```bash
cp Secrets.example.plist "Fantasy Fitness/Config/Secrets.plist"
```

Add values from **Supabase Dashboard → Project Settings → API**:

```xml
<key>SUPABASE_URL</key>
<string>https://YOUR-PROJECT-REF.supabase.co</string>
<key>SUPABASE_ANON_KEY</key>
<string>YOUR_ANON_OR_PUBLISHABLE_KEY</string>
```

`Fantasy Fitness/Config/Secrets.plist` is ignored by Git. Never commit service-role keys or other secrets. Without valid Supabase configuration, the app can run in offline demo mode with sample data.

### 4. Configure auth

Supabase email auth is available by default. To enable additional providers:

- **Sign in with Apple:** configure the capability and Apple Client ID for `com.appteamcarolina.Fantasy-Fitness`.
- **Google:** configure the provider and OAuth redirect settings in Supabase.

### 5. Deploy food search

Create a free [USDA FoodData Central](https://fdc.nal.usda.gov/api-key-signup.html) API key, then deploy the Edge Function:

```bash
supabase secrets set USDA_API_KEY=YOUR_USDA_API_KEY
supabase functions deploy food-search
```

The function is located in `supabase/functions/food-search/`.

## Run and test

Open `Fantasy Fitness.xcodeproj`, select the **Fantasy Fitness** scheme and an iPhone simulator, then press **Run**.

Run Edge Function tests with Deno:

```bash
den test --allow-read=supabase/functions supabase/functions/
```

## Core architecture

- `Fantasy_FitnessApp.swift` creates the app and injects the global `GameStore`.
- `RootView.swift` handles title, authentication, onboarding, and entering the main app.
- `ContentView.swift` provides the five-tab navigation experience.
- `GameStore` owns app-level state, authentication, server snapshots, and network-only actions.
- `SyncService` manages offline uploads and server refreshes.
- `LocalStore` preserves unfinished workouts and pending data in SwiftData.
- Supabase migrations remain the source of truth for rewards, quest progress, stats, and inventory.

The client submits raw activity. The server validates it and calculates XP, loot, Energy, and quest progress. Battle presentation logic can run locally, but competitive battle resolution must remain server-authoritative.

## Offline behavior

- Workouts, sets, meals, plates, and sleep check-ins are saved locally first.
- Pending changes are queued with device-generated UUIDs and uploaded later.
- Server-owned snapshots are cached for immediate startup and refreshed in the background.
- Sync runs on app launch, foreground activation, connection recovery, and after logged activity.
- Server errors or refused uploads remain visible until resolved or retried.

## Privacy

The app uses HealthKit summaries for fitness and sleep quests. Keep raw health records on the device and upload only the minimum summaries needed by the server. Health data must not be used for advertising. A public app should include an appropriate privacy policy before distribution.

## Contributing

1. Follow the existing feature-folder structure.
2. Keep reward and inventory calculations in Supabase—not in the iOS client.
3. Use SwiftData and the pending queue for user-created offline data.
4. Keep RLS enabled on every player-owned table.
5. Add migrations instead of editing previously applied migration history.

## License

No license has been specified yet.
