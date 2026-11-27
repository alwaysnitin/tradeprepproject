# Tradeprep — Accounts & Login Spec

**Status:** Approved · **Date:** 27 Nov 2026 · **Owner:** Nitin Yadav

## 1. Decisions (locked)

| Area | Decision |
|---|---|
| App framework | **Expo (React Native)**. Existing HTML lessons run in a WebView at first; native screens for login, Me page, journal and leaderboard |
| Auth provider | **Supabase Auth** (Postgres backend) |
| Guest access | Guests get the Welcome lesson plus **Lessons 1–2** only |
| Daily challenge | **Account holders only** |
| Age | **18+ only**, confirmed on the very first screen, before any lesson |
| Store ratings | App Store 18+; Google Play target audience 18+ |

## 2. Sign-in methods

**At launch**
1. **Sign in with Apple** (required in practice by App Store guideline 4.8 once Google is offered)
2. **Google**
3. **Email one-time code** (no passwords)

**After launch**
4. **Passkeys** (Face ID / fingerprint) for returning users
5. **Discord** (crypto community fit; future Discord role/server tie-in)

**Not doing:** Facebook, phone/SMS codes (cost and fraud), wallet login, X/Twitter, Microsoft/GitHub.

## 3. User journey

1. **First launch.** Age gate: "I confirm I'm 18 or over". Under-18 → polite block screen, no content.
2. **Silent guest account** created (Supabase anonymous sign-in). Progress, streak and lesson answers are saved to the server from day one.
3. Guest takes **Welcome + Lessons 1–2**.
4. **Opening Lesson 3, the daily challenge, the leaderboard or the journal** → sign-up wall.
   - Value message: unlock ~98 more lessons, daily challenge, streaks, leaderboard, trading journal, progress saved across devices.
   - Buttons: Apple · Google · Email, plus "Already have an account? Sign in".
5. **Upgrade, don't replace.** The chosen sign-in method is linked to the existing guest account so Lessons 1–2 progress carries over.
6. **Profile setup** (one screen, details in section 5).
7. Land on Lesson 3.

**Home screen for guests:** daily challenge shown as a locked teaser card that goes to the sign-up wall.

## 4. Feature access

| Feature | Guest | Account |
|---|---|---|
| Welcome + Lessons 1–2 | ✅ | ✅ |
| Lesson 3 onwards | 🔒 | ✅ |
| Daily challenge | 🔒 (teaser) | ✅ |
| Leaderboard | 🔒 | ✅ |
| Trading journal / P&L tracker | 🔒 | ✅ |
| Streaks | Local only | Synced |
| Glossary, motivation cards | ✅ | ✅ |

**Enforcement is on the server.** Lesson 3+ content and challenge data are served only to signed-in (non-anonymous) users, via Supabase row-level security policies (check the `is_anonymous` claim in the JWT). The lock in the app is only for the user experience.

## 5. Profile setup (after sign-up)

- **Username**: required, unique, profanity-filtered (shown on the leaderboard)
- **Experience level**: new / some / experienced
- **Goal**: free-text or picker (for later personalisation)
- **Daily reminder**: opt-in
- **Marketing emails**: separate opt-in, unticked by default (UK GDPR / PECR)
- **Accept** Terms, Privacy Policy and the education-only notice (store which version and when)
- **18+ re-confirmation** stored with a timestamp
- **Waitlist bonus**: if the email matches a waitlist entry, apply 3 months free automatically

## 6. Account rules

- **One person, many sign-in methods.** Auto-link where emails match.
- **Apple "Hide My Email" relay addresses** won't match other accounts → add "Link another sign-in method" on the Me page.
- **In-app account deletion** (required by both stores): delete server data, revoke the Apple token, confirm by email.
- **Data export** on request (GDPR).
- **Sessions:** tokens in secure storage (expo-secure-store → Keychain/Keystore), automatic refresh, "Sign out of all devices".
- **Abuse controls:** rate-limit email codes, CAPTCHA on repeated failures, email verification is built into the code flow.

## 7. Edge cases

| Case | Handling |
|---|---|
| Guest reinstalls the app | Guest progress is lost (acceptable). Prompt to sign up after Lesson 2 to protect progress |
| Guest signs up with an email that already has an account | Offer "Sign in instead"; merge guest progress into the existing account (keep the higher progress) |
| Signed-in user on a second device | Progress syncs from the server |
| Offline | Cached lessons work; progress queues and syncs when back online |
| User says they're under 18 | Block. Don't create an account, store nothing |

## 8. Analytics (day one)

Funnel: install → age gate passed → Lesson 1 done → Lesson 2 done → wall shown → sign-up started → sign-up completed (by method) → Lesson 3 started.
Also track: drop-off per sign-in method, and the time from wall to sign-up.

## 9. Tech notes

- **Expo libraries:** `expo-apple-authentication`, `@react-native-google-signin/google-signin` (or `expo-auth-session`), `@supabase/supabase-js`, `expo-secure-store`, `react-native-webview`, `expo-dev-client`
- **Supabase:** anonymous sign-ins on; Apple, Google and email OTP providers; manual identity linking on; row-level security policies on `lessons`, `progress`, `challenges`, `journal_entries`, `leaderboard`
- **WebView bridge:** lesson pages post progress events to the app (`postMessage`) instead of using localStorage, and the app writes them to Supabase
- **Lesson content** moves to JSON over time (the template already separates content from engine)
- **Apple developer setup:** Services ID, key, and return URL for Sign in with Apple; Google OAuth client IDs for iOS, Android and web

## 10. Supabase project settings (chosen at creation)

| Setting | Value | Consequence |
|---|---|---|
| Enable Data API | **On** | `supabase-js` can read/write tables |
| Grant API access to new tables automatically | **Off** | Every table needs an explicit `grant ... to authenticated` (or `anon` for truly public data) in its migration |
| Enable RLS on new tables automatically | **On** | Every table needs at least one policy before it returns rows |
| Region | London (eu-west-2) | UK GDPR, low latency |

Debugging hints: `permission denied for table X` = missing grant. Empty result, no error = missing or too-strict RLS policy. Guests (anonymous sign-in) use the `authenticated` role, so use the `is_anonymous` JWT claim to tell them apart in policies.

Environments: **local** (Supabase CLI in Docker, Mailpit catches OTP emails), **staging** (separate hosted project, used by TestFlight / Play internal builds), **prod** (live users only). Hosted projects use a custom SMTP sender (e.g. Resend); the built-in sender allows only a handful of emails per hour.

## 11. Testing plan

**Builds:** use an Expo **development build** (`expo-dev-client`), not Expo Go. Expo Go lacks the native Google sign-in module and runs Apple sign-in under Expo's own app ID.

**Debug panel (dev builds only):** shows user ID, guest yes/no, linked sign-in methods. Buttons: Reset to fresh guest, Mark Lessons 1–2 done, Delete account, Switch environment.

**Per sign-in method**
- **Guest:** Reset → age gate → Lessons 1–2 → wall at Lesson 3, daily challenge, leaderboard.
- **Email code:** local = read code in Mailpit; staging = Gmail plus-addresses (`you+t1@gmail.com`).
- **Google:** 2–3 spare Google accounts, added as test users while the OAuth consent screen is in Testing mode. Register SHA-1 fingerprints for the debug and EAS keystores, or Android sign-in fails silently.
- **Apple:** needs the paid Apple Developer account; real iPhone or simulator signed into an Apple ID. Apple sends name/email only on the first sign-in: reset via Settings → Apple ID → Sign in with Apple → Tradeprep → Stop Using. Test both Share My Email and Hide My Email.

**Scenarios**
1. Guest completes Lessons 1–2, signs up with each method → progress kept
2. Guest signs up with an email that already has an account → offered sign-in, progress merged
3. Same email via Google then email code → one account
4. Hide My Email account → links Google from the Me page
5. Under-18 at the age gate → blocked, nothing stored
6. Sign out, sign in on a second device → progress synced
7. Delete account → data gone, Apple token revoked, same email can register fresh
8. Server lock: call Lesson 3 data with a guest token → refused (test the database directly)
9. Offline lesson → progress syncs when back online

**Automation (once flows settle):** Maestro for in-app flows (Apple/Google popups stay manual); pgTAP / `supabase test db` for RLS rules.

**Store review:** one reviewer email that always accepts a fixed code (Supabase auth hook), entered in App Store Connect and Google Play "App access". Without it the first submission is likely rejected.

## 12. Build order

1. **Milestone 1:** Expo dev build, Supabase client, 18+ gate, anonymous guest, Lesson 1–2 placeholders, sign-up wall at Lesson 3, email OTP sign-up that keeps guest progress, username/profile screen, Me page with sign out, debug panel, first migration (tables, grants, RLS).
2. **Milestone 2:** Google sign-in, account linking, "Link another sign-in method".
3. **Milestone 3:** Sign in with Apple, account deletion (with Apple token revoke), data export.
4. **Milestone 4:** WebView bridge for the real lesson pages, analytics funnel, store reviewer account.

## 13. Open items

- [ ] Wording of the 18+ gate and the under-18 screen
- [ ] Do streaks count before sign-up?
- [ ] Privacy Policy and Terms drafts (needed before store submission)
- [ ] Waitlist data location (where the emails are stored) for the 3-months-free match
- [ ] Pricing / subscription model (affects the wall message)
- [ ] App ID (e.g. `com.tradeprep.app`), fix before first build
