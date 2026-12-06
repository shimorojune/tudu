# Tudu on Android (and later iOS): phased plan

Status: phase plan, 6 Dec 2026, awaiting Rohit's approval of the phasing. No canvas drafts and no code yet. Each phase
still goes through the project workflow on its own: canvas draft, Rohit approves, proposal with test scenarios in
`docs/plans`, Rohit approves, then build.

This replaces one line of `docs/rewrite/plan.md` ("Phone and tablet are the responsive web app ... No native app, no
push") once Phase 1 ships.

## 1. Why native, and what "native" means here

The phone today is the responsive web app. It cannot do what Rohit wants next: a voice assistant, a PA that messages
you, push, background work, and a layout that moves in step with the keyboard. So: a React Native app, Android first,
iOS after.

The bar for "smooth" is concrete, and every phase's canvas draft and tests hold to it:

- Tapping **+** opens Quick Add as a sheet that rises with the keyboard, frame for frame
  (`react-native-keyboard-controller` + Reanimated). No jump, no second layout pass.
- Gestures are real: swipe a row, long-press to drag, pull to refresh, drag a sheet down to close
  (`react-native-gesture-handler`). Springs, not fixed-time easing, for anything the finger lets go of.
- Lists stay at 60 fps with a few hundred rows (`@shopify/flash-list`).
- Ticking a task, adding one and moving one show at once, offline too (the existing outbox).

## 2. Stack

| Piece               | Choice                                                                                                                                    | Why                                                                                                                                                      |
| ------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| App                 | Expo (SDK 57 or newer at start), dev builds, no Expo Go                                                                                   | Native modules (keyboard controller, notifications, speech) need a dev build anyway. SDK 56 has a Hermes memory regression with Reanimated, fixed in 57. |
| Navigation          | Expo Router                                                                                                                               | File routes, deep links (`tudu://task/T-123`) for push and shared task links.                                                                            |
| Motion and gestures | Reanimated 4, Gesture Handler, keyboard-controller                                                                                        | The smoothness bar above.                                                                                                                                |
| Lists               | FlashList                                                                                                                                 | Long days and the Backlog.                                                                                                                               |
| Data                | `@tanstack/react-query` + `@tudu/client` `TaskStore` + `Outbox`                                                                           | Same store, same mutations, same last-write-wins as web and Mac.                                                                                         |
| Local storage       | `expo-sqlite` for the outbox and the persisted query cache, `expo-secure-store` for the session                                           | The app opens on your last-seen day instantly, with no network.                                                                                          |
| Auth                | Better Auth `expoClient` (`@better-auth/expo`) + the existing `emailOTPClient`                                                            | Same email-code sign-in. Session cookie kept in SecureStore and sent as a header.                                                                        |
| Live updates        | `/api/events` SSE through `react-native-sse` while the app is open; push wakes it otherwise                                               | RN has no `EventSource`.                                                                                                                                 |
| Rich text           | Tiptap inside a WebView (Phase 2)                                                                                                         | Rewriting the editor natively is months; the WebView is good enough for notes, not for lists.                                                            |
| Drawing             | Excalidraw inside a WebView, view first, edit later                                                                                       | Same reason.                                                                                                                                             |
| Push                | Firebase Cloud Messaging (Android), APNs (iOS), through `expo-notifications`                                                              | Needed for the PA and for sync while closed. A new Firebase project, not the old leaked one.                                                             |
| Voice               | On-device speech to text (`expo-speech-recognition`, Android SpeechRecognizer / iOS SFSpeechRecognizer), `expo-speech` for spoken replies | Free, fast, private by default. Server-side speech to text only if accuracy is not good enough.                                                          |
| Builds              | GitHub Actions (Gradle after `expo prebuild`), EAS only if we need its iOS signing help                                                   | Free on a public repo, no EAS build quota.                                                                                                               |

### Where the code lives

```
apps/mobile          new: Expo app (screens, native wiring)
packages/core        unchanged, already pure TS: dates, hours, nudges, quick add parsing, positions, due words
packages/client      small changes so it runs in RN (below)
packages/tokens      new: generated from packages/ui/tokens.json into a typed RN theme (light + dark)
packages/ui          stays web only (Radix, Tiptap, CSS)
```

What `@tudu/client` needs, found by reading it (master `d81f4e9`):

- `OutboxStore` is already an interface. Add `SqliteOutboxStore` in `apps/mobile` (not in the package, so the package
  stays free of native deps). The `IndexedDbOutboxStore` WebKit workarounds do not apply.
- `createApi` sends `credentials: 'include'` and relies on cookies. Add an optional `headers()` hook so mobile can
  attach the session cookie from SecureStore (what `expoClient` hands back). `upload` already falls back to `fetch`.
- `connectEvents` takes an `EventSource` option already; pass `react-native-sse`'s. It builds a URL against
  `location.href` when there is one, which RN lacks; it already falls back. Needs one test with the RN source.
- `TaskStore` and `NotebookStore` have no DOM use. They should run as they are; Phase 0 proves it with the existing
  `tasks.test.ts` run under the RN Jest preset.

Server changes (small, all in Phase 0):

- Add Better Auth's `expo()` server plugin and the app scheme (`tudu://`) to trusted origins.
- `/api/me` and `/api/sync` already serve everything Phase 1 needs. No new task routes.
- Phase 3 adds a `devices` table (push token, platform, last seen) and a sender. That is a migration, so: back up the
  prod DB before releasing it, as with every migration.

## 3. Design

The canvas has phone boards today (`A-Phone`, `D-Phone`, `J-Phone` ...), but they are the responsive web app. Native
gets its own canvas page, **Mobile**, and its own section in the design system:

- Same Tudu Paper tokens and type, generated from `tokens.json`, so web and phone can't drift on colour.
- Native patterns where they are better than the web ones: bottom sheets instead of dialogs, a bottom tab bar instead
  of the sidebar, swipe actions on rows, long-press menu instead of right-click, system share sheet.
- Every board in light and dark, with loading, empty, offline and error states, and a motion board per phase.
- Rohit dislikes custom popups and wants native OS UI where the OS has one. So: real Android
  notifications, the system date picker, the system share sheet.
- Android-first look: Material touch sizes (48 dp) and edge-to-edge layout, Tudu's look on top. Not Material You
  colours.

## 4. Phases

Sizes are rough, for one person working with Claude threads, and assume no surprise in Phase 0. They are there to
compare phases, not to promise dates.

### Phase 0: Foundations (S, about 1 week, nothing you'd use yet)

- `apps/mobile` Expo skeleton in the pnpm monorepo (Metro configured for workspace packages, pnpm `node-linker`
  checked against Expo's monorepo guide).
- `packages/tokens` generator and a test that fails when `tokens.json` changes without a regenerate.
- `@tudu/client` changes listed above, plus `SqliteOutboxStore`.
- Server: `expo()` auth plugin, trusted origin.
- CI: `mobile` job (typecheck, Jest, Android debug build, one Maestro smoke flow on an emulator against a server in the
  same job). Signed release APK/AAB build on tags.
- A Play Console account (one-time fee, Rohit's) with an internal testing track.

Exit: a signed build on Rohit's phone from the internal track that signs in and shows today's count.

### Phase 1: MVP, "today in your pocket" (M, about 3 to 4 weeks)

In:

- **Sign in** with email and the 6-digit code (Android SMS/email code autofill where it works), sign out.
- **Space switcher** (one space at a time, plus All spaces read-only if cheap; decide in the canvas draft).
- **Today**: your list in your order, tick and untick with the tick animation, swipe right to tick, swipe left for
  Tomorrow / Backlog. Pull to refresh. Due words (today, tomorrow, yesterday) from `core`.
- **Backlog**: the same list, swipe to move to Today.
- **Quick Add**: the + button, sheet that rides the keyboard, title with `#project` picking a project (same parser as
  web), Planned day, Due day. Lands at once, syncs later.
- **Task detail** (light): title, planned, due, project, subtasks, tick. Notes shown as plain read-only text with
  "Open on web/Mac to edit" until Phase 2.
- **Offline**: opens on the last-seen data with no network, every change queues in the outbox, a calm "Offline" line,
  not an error.
- **Live**: changes from Mac or web show up while the app is open (SSE), and on resume.
- Light, dark and follow-system theme. Haptics on tick and drop.

Out (on purpose): week view, drag to reorder, rich text editing, Notebook, Inbox, people and sharing, Jira, settings
beyond theme and sign out, notifications, widgets, iOS.

Exit: Rohit uses it as his phone Tudu for a week and the web app on his phone is no longer needed for daily lists.

### Phase 2: Daily driver (L, about 4 to 6 weeks)

- **Week** view and drop a task onto another day; long-press drag to reorder within a day (Reanimated, auto-scroll).
- **Group by project** switch, project picker, right-click menu as a long-press menu.
- **Full task detail**: rich notes (Tiptap WebView, keyboard-synced toolbar), comments, attachments from camera,
  photos and files, Jira fact (read).
- **Inbox** (invites, notices, Jira count), **Search**.
- **Notebook**: list, read, write notes (same WebView editor), view drawings; editing drawings stays on Mac/web unless
  the WebView proves good enough.
- **Share to Tudu**: share text or a link from any app to make a task.
- **Settings**: working hours, account, theme, About with version.
- Home screen **widget** (today's tasks, tap to tick) if Phase 1 shows people open the app mostly to glance.

### Phase 3: Notifications and the PA (L, about 4 to 6 weeks, after Ask Tudu exists on the server)

Depends on the Ask Tudu work (canvas page `ask-tudu`, draft 1 awaiting approval). The plan there puts the agent on the
server (`/ask`, Claude Haiku, tools lifted from the MCP server). Mobile is a second client of that, not its own agent.

- **Push plumbing**: FCM, `devices` table, a server sender, deep links from a notification to the task or the chat.
  Push also nudges the app to sync while it is closed (data message, no visible notification).
- **Nudges on the phone**: the same working-hours nudges the Mac has, as local scheduled notifications computed from
  `core/nudges.ts`, so they work offline. Only one device nudges at a time (the one you used last), so you don't get
  the same nudge on Mac and phone.
- **Ask Tudu pane**: the chat as a full screen with the same task cards and Undo as the desktop design.
- **The PA messages you**: reminders and the evening check-in arrive as notifications with **Reply** inline (Android
  RemoteInput); your reply goes to `/ask` without opening the app. Opening it lands in the chat.
- Quiet hours follow working hours; one switch to turn the PA off.

### Phase 4: Voice assistant (M, about 3 weeks)

- **Hold to talk** in Ask Tudu and on the + button: on-device speech to text, words show live as you speak, letting go
  sends. Replies can be read aloud (switch, off by default).
- **From outside the app**: an app shortcut ("Talk to Tudu") on the launcher icon, a Quick Settings tile, and the
  widget's mic. Android's assistant App Actions only if Google still supports them for third-party apps then (check
  at proposal time).
- Not planned: always-listening wake word. It costs battery, needs a foreground service Play is strict about, and
  sends far more audio than anyone wants. Revisit only if Rohit asks.

### Phase 5: iOS (M, about 2 to 3 weeks once Phases 1 to 3 are stable)

- Same app, iOS build in CI on `macos-latest`, TestFlight, APNs, App Store review.
- Needs an Apple Developer account (yearly fee, Rohit's).
- iOS cannot reply to a notification as freely as Android in every case and has no Quick Settings tile; the canvas
  draft for this phase marks the differences.
- Could move earlier (right after Phase 1) if Rohit wants iPhone users sooner. It roughly doubles QA per change from
  that point on, which is why it sits last.

## 5. Tests

Nothing runs on Rohit's Mac. Every check below runs in GitHub Actions, and the phone checks that need a human are
listed as manual cases for Rohit's own phone.

| Level         | Tool                                                                                 | Where                                                       | What                                                                                                                                                                                        |
| ------------- | ------------------------------------------------------------------------------------ | ----------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Unit          | Vitest (as now)                                                                      | `ubuntu-latest`                                             | `core` and `client` additions: header hook, SSE with an RN source, SQLite outbox against a fake, tokens generator.                                                                          |
| Component     | Jest + `jest-expo` + React Native Testing Library                                    | `ubuntu-latest`                                             | Screens and rows: states (loading, empty, offline, error), tick, Quick Add parsing into chips, theme. Reanimated in its Jest mock.                                                          |
| End to end    | Maestro flows on an Android emulator (`reactivecircus/android-emulator-runner`, KVM) | `ubuntu-latest`, server + Postgres in the job, like web E2E | Sign in with the test code route, add a task offline then come online, tick, move to Backlog, a change from the web API showing up live. Each flow makes its own user, as the web E2E does. |
| Performance   | Flashlight (Android perf score) on the E2E build, report only at first               | same job, nightly                                           | Frame rate while scrolling Today with 300 tasks and while Quick Add opens. Becomes a gate once we have a baseline.                                                                          |
| iOS (Phase 5) | Maestro on a simulator                                                               | `macos-latest`                                              | Same flows.                                                                                                                                                                                 |
| Manual        | `docs/tests/mobile-*.md`, `MC-MB..` cases                                            | Rohit's phone, internal track build                         | Keyboard feel, haptics, notification Reply, voice. Things an emulator can't judge.                                                                                                          |

Case ids follow the repo rule (`MB1-U01`, `MB1-E01`, ...), listed in `docs/tests/mobile-<phase>.md`. Flakes go
through the existing Flake check workflow, with a mobile job added.

CI cost: the repo is public, so standard hosted runners are free. The emulator job adds roughly 10 to 15 minutes; it
runs only when `apps/mobile`, `packages/client`, `packages/core` or the server's auth or sync code change (path
filters).

## 6. Risks

- **pnpm monorepo and Metro.** Symlinked workspace packages are the usual pain. Phase 0 exists to hit this first.
  Fallback: `node-linker=hoisted` for the mobile app only.
- **Auth on RN.** The cookie session through `expoClient` together with `emailOTPClient` is not documented as a pair.
  If it fights us, the fallback is the OAuth/app-token flow the MCP server already has (`tuduat_` tokens, 30-day
  refresh), which is built for non-browser clients.
- **Sync while closed.** Android kills background work. The app never relies on it: outbox flushes on open, on resume
  and on a push wake. A change made offline and the app swiped away waits until next open. Acceptable for Phase 1.
- **WebView editor.** Tiptap in a WebView can feel non-native (selection handles, keyboard). If Phase 2's draft shows
  that it's bad, the fallback is plain text notes on mobile with formatting shown but not edited.
- **Push and Play policy.** Notification permission prompt on Android 13+, exact alarm rules for timed reminders,
  data-safety form. Small, but each blocks a release if missed.
- **PA cost and privacy.** Ask Tudu sends task text to Anthropic. Opt-in, as the Ask Tudu draft already proposes.
- **Drift.** A third client means three places to change for any task feature. Rule from now: a feature proposal says
  whether mobile gets it now, later, or never, and the canvas Mobile page is updated in the same PR as the app.

## 7. Decisions for Rohit

1. **Phasing and order** above (iOS last). Recommended as written.
2. **Phase 1 scope**: is the In/Out list right? Biggest question: drag to reorder in Phase 1 or 2 (recommended 2).
3. **Distribution**: Play internal testing track (recommended; needs a Play Console account) or a plain APK from
   GitHub releases for now.
4. **Accounts Rohit creates**: Play Console (Phase 0), a new Firebase project (Phase 3), Apple Developer (Phase 5).

After approval: canvas draft for Phase 0's only visible bit (sign in) and all of Phase 1, on a new **Mobile** page,
then the Phase 0 + 1 proposal with its test scenarios.
