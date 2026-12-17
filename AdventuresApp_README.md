# AdventuresApp

A cross-platform social events app built with React Native, Expo and TypeScript, backed by Supabase. Users create events, invite friends, RSVP, share photos during and after the event, and chat.

**Status:** in active development.

<!-- TODO: add 3-4 screenshots or one short GIF here. This is the single most useful thing on the page. Example:
<p align="center">
  <img src="docs/screens/home.png" width="220" />
  <img src="docs/screens/event.png" width="220" />
  <img src="docs/screens/chat.png" width="220" />
</p>
-->

## Features

- **Events:** public or private, with title, description, category, start and end dates, a cover image and up to two description images
- **Location:** Google Places autocomplete, storing the place ID, formatted address and coordinates on each event
- **Invitations and RSVPs:** invited, going, maybe and declined states
- **Friends:** requests that can be accepted or blocked
- **Event photos:** attendees post photos within a time window around the event
- **Chat:** in-app messaging through Stream Chat

### In progress

- **Push notifications:** the `push_tokens` table and its access policies are in place (one Expo push token per user and device, with platform and `last_seen_at`). Client-side registration and delivery are being built

<!-- TODO: delete any feature above that is not implemented yet, and add any that are missing. -->

## Architecture

```
┌──────────────────────────────┐        ┌────────────────────────────────────┐
│ Mobile client                │        │ Supabase                           │
│ React Native + Expo Router   │◄──────►│ Postgres + Row-Level Security      │
│ TypeScript, Zustand          │  JWT   │ Auth                               │
│                              │        │ Storage (3 buckets)                │
│                              │        │ Edge Function: stream-token        │
└──────────────┬───────────────┘        └────────────────────────────────────┘
               │
               ├── Stream Chat        (messaging; tokens issued server-side)
               ├── Google Places      (location search)
               └── Expo Push          (notifications, in progress)
```

The client talks directly to Supabase using the signed-in user's JWT. There is no custom API server. Authorisation lives in the database as row-level security policies, so the rules hold regardless of which client makes the request.

## Tech stack

| Area | Tools |
|---|---|
| App | React Native 0.81, React 19, Expo 54, Expo Router, TypeScript |
| State | Zustand, React Context |
| UI | Reanimated, Gesture Handler, `@gorhom/bottom-sheet`, FlashList, `react-native-svg` |
| Backend | Supabase: Postgres, Auth, Storage, Edge Functions |
| Messaging | Stream Chat (`stream-chat-expo`) |
| Location | Google Places Autocomplete, `expo-location` |
| Media | `expo-image`, `expo-image-picker`, `expo-image-manipulator` |
| Tooling | ESLint, Prettier, pinned Node version via `.nvmrc` |

## Data model

Six tables in the `public` schema:

| Table | Purpose |
|---|---|
| `profiles` | One row per user, keyed to `auth.users`. Unique username, minimum 3 characters |
| `events` | Hosted events, with a `visibility` enum (`public`, `private`) |
| `attendance` | Links users to events. Status enum: `invited`, `going`, `maybe`, `declined`. Records who invited them |
| `friends` | Requester and addressee. Status enum: `pending`, `accepted`, `blocked` |
| `event_photos` | Photos posted to an event, with the poster |
| `push_tokens` | Groundwork for push notifications: Expo push token per user and device, with platform (`ios`, `android`, `web`) and `last_seen_at` |

Integrity rules are enforced by the database, not the client:

- **Enums** model every state machine explicitly
- **Check constraints** cap description images at two, restrict push platforms to known values and require a minimum username length
- **Generated `pair_key` on `friends`:** the two user IDs are ordered and joined into one string with a unique constraint. This stops A→B and B→A creating two friendships for the same pair
- **A `SECURITY DEFINER` function, `handle_new_user`,** provisions profile rows for new auth users. Public execute permission is revoked so it cannot be called directly through the API

## Authorisation model

Every table has row-level security enabled, and policies are written per operation.

| Table | Read | Write |
|---|---|---|
| `profiles` | Anyone | Insert and update own row only |
| `events` | Public events, own events, or events you attend | Insert as host; update own; delete own **only before the start time** |
| `attendance` | Own rows, or all rows for events you host | Hosts can invite; users can self-join **public** events only; users update only their own status |
| `friends` | Rows you are part of | Insert only as requester; **only the addressee can accept or block**; either party can delete |
| `event_photos` | Host and attendees of the event | Host or `going` attendees, **only from 2 hours before the start until 24 hours after the end** |
| `push_tokens` | Own rows | Own rows |

Design decisions worth calling out:

- **Cross-table checks live in helper functions.** `is_event_host` and `is_event_attendee` are `SECURITY DEFINER` functions used inside policies. Policies on `events` and `attendance` originally referenced each other and caused recursion; moving the membership checks into functions that bypass RLS resolved it (migration `fix_events_attendance_rls_recursion`)
- **`(select auth.uid())` instead of a bare `auth.uid()`.** Wrapping the call in a subselect lets Postgres evaluate it once per statement rather than once per row, which matters on larger tables. This came out of the Supabase advisor fixes (migration `rls_advisor_fixes`)
- **Time-windowed uploads.** The photo window is enforced in the database, and the same rule is repeated at the storage layer, so it cannot be bypassed by uploading directly to a bucket. When an event has no end date, a four-hour duration is assumed
- **Path-based storage ownership.** Storage objects are stored under a folder named after the event ID. Storage policies read that folder name and check the caller's relationship to that event

## Storage

Three buckets, each with its own policies:

- `avatars`: authenticated users can insert, update and delete
- `event-covers`: only the event's host can upload or replace a cover, verified by the event ID in the object path
- `event-photos`: uploads follow the same time window and attendee rules as the table; reads are limited to the host and attendees

## Chat

Stream Chat needs a signed user token, which requires the Stream API secret. That secret must never ship in a mobile app, so tokens are issued by a Supabase Edge Function, `stream-token`, deployed with JWT verification on. The client sends its Supabase session, the function checks it and returns a token for that user only.

## Migrations

Schema changes are versioned migrations, applied in order:

1. `initial_schema`: tables, enums, constraints, base policies
2. `rls_advisor_fixes`: policy performance and safety fixes from the Supabase advisor
3. `revoke_handle_new_user_public_execute`: locks down the sign-up function
4. `event_photos`: photo table and its upload window
5. `fix_events_attendance_rls_recursion`: policy recursion fix described above
6. `event_covers_storage_select`: storage read policy for cover images
7. `drop_events_capacity`: removes a capacity column

## Project structure

```
app/          Expo Router screens and navigation
src/          Components and app logic
contexts/     React context providers
supabase/     Migrations and Edge Functions
types/        Shared TypeScript types
utils/        Helpers
assets/       Fonts, images, icons
```

<!-- TODO: check this matches what is actually in each folder. -->

## Roadmap

<!-- TODO: optional but valuable. Two or three honest bullets, e.g. automated tests and CI, offline support, accessibility. Shows judgement. -->

## Licence

Copyright (c) Noah Elsner. All rights reserved. This repository is published for portfolio review.
