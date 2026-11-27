# Tradeprep — project brief for Claude Code

Tradeprep is a mobile app (iOS + Android) that teaches beginners crypto day trading (ICT method) through short interactive lessons, chart puzzles, a daily challenge, a trading journal and a leaderboard. Education only, never financial advice.

**Read `docs/accounts-and-login-spec.md` before any work on accounts, login, guest access or the database.** It is the approved spec.

## Stack

- **App:** Expo (React Native), JavaScript with ES Modules, Expo Router. Use a development build (`expo-dev-client`), not Expo Go.
- **Backend:** Supabase (Postgres, Auth, Edge Functions in TypeScript/Deno, Storage).
- **Lessons:** existing lessons are self-contained HTML/CSS/vanilla JS pages. They run in `react-native-webview` for now and report progress to the app via `postMessage`.

## Rules

- **Secrets:** never commit `.env` or any key. Only `EXPO_PUBLIC_SUPABASE_URL` and `EXPO_PUBLIC_SUPABASE_ANON_KEY` (publishable) go in the app. The service_role/secret key and DB password are never used in app code, only in Edge Function secrets.
- **Database changes go through migrations** in `supabase/migrations/` (`supabase migration new <name>`). Never change the hosted schema by hand.
- **Every table:** RLS is on (auto). Write at least one policy and an explicit `grant` (auto-grant is off). Grant to `authenticated` by default; `anon` only for truly public data.
- **Guests** are anonymous Supabase users with the `authenticated` role. Tell them apart in policies with `(auth.jwt() ->> 'is_anonymous')::boolean`.
- **Server-side enforcement:** Lesson 3+, daily challenge, leaderboard and journal must be refused to guests by RLS, not only hidden in the UI.
- **Upgrade, don't replace:** signing up links the new identity to the existing anonymous user (`updateUser` / `linkIdentity`) so progress carries over.
- **Tokens** stored with `expo-secure-store`.
- **UK English** in all user-facing text. Plain words. Never promise profit.
- **Brand:** page `#f3f1ec`, card `#fffdf9`, ink `#22303a`, muted `#5f6c75`, accent `#2f6d8a`, good `#2c7651`, gentle (wrong answers) `#86601c`. Never red for wrong answers. System font stack.
- Plan before building; build one milestone at a time (see section 12 of the spec); keep commits small.

## Environments

- **local:** `supabase start` (Docker). OTP emails appear in Mailpit (URL printed by `supabase start`).
- **staging / prod:** separate hosted Supabase projects. Prod is never used for testing.

## Useful commands

```bash
npx expo start --dev-client      # run the app against a dev build
eas build --profile development  # make a dev build
supabase start / stop            # local backend
supabase migration new <name>    # new migration
supabase db reset                # rebuild local DB from migrations
supabase db push                 # apply migrations to the linked hosted project
supabase test db                 # pgTAP tests (RLS checks)
```
