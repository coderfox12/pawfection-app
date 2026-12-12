# 0001 – Tech stack: Expo (React Native) + Supabase

- **Status:** Proposed – the team decides
- **Date:** 2026-12-12 (updated: demo first)

## Context

- The first product is a **mobile app** that guides the test (see [PROJECT_KNOWLEDGE.md](../../PROJECT_KNOWLEDGE.md)).
- **Main goal now:** a demo that we show live in our next presentation ([demo-mode.md](../product/demo-mode.md)). It must look like a real app.
- A release in the App Store or Google Play is not planned for now, but it should stay possible.
- The app needs: a camera to scan barcodes of food packs, daily reminders, a diary, a PDF report for the vet, and later a shop/configurator.
- The team’s first idea was **React + Supabase**.

## Decision (proposal)

**App: Expo (React Native) with TypeScript**

- React Native uses React, so the team’s React idea still fits. Plain React for the web cannot be published in the app stores; React Native can.
- Expo gives **one codebase for iOS, Android and web**.
- Expo **EAS** builds the app and submits it to the App Store (`eas submit --platform ios`) and Google Play (`eas submit --platform android`).
- `expo-camera` can scan barcodes on Android, iOS and web.
- `expo-notifications` can schedule the daily diary reminder.
- Start a project with `npx create-expo-app@latest`.

**Data for the demo: local only**

- The demo uses prepared demo data stored in the app. It works without internet and without login.

**Backend later (optional): Supabase**

- Only needed if we want real accounts or shared data.
- Login (email, later Apple/Google), Postgres database, file storage (diary photos, PDF reports).
- Row Level Security: each owner can only see the data of their own dogs.
- Official guide for Expo: https://supabase.com/docs/guides/getting-started/quickstarts/expo-react-native
- Choose an **EU region** for the project (GDPR).

## Alternatives we considered

| Option | Why not (for now) |
|---|---|
| React web app only (e.g. Next.js) | Cannot go into the app stores. Reminders on iPhone are limited. |
| Flutter | Different language (Dart). The team already knows React. |
| Fully native (Swift + Kotlin) | Two codebases. Too much work for a student team. |
| Firebase instead of Supabase | Works too, but Supabase uses SQL/Postgres, which fits our data (dogs, phases, diary, ingredients) well. |

## Consequences

- Everyone needs Node.js (LTS). The web version runs in any browser; that is also our safe option for the projector.
- Testing on a phone: Android works easily. On iPhone, Expo Go was not always up to date in the App Store in 2026, so check this early before the presentation.
- App Store and Google Play accounts are needed only if we ever publish (Apple charges a yearly fee).
- Payments in the app must follow App Store and Google Play rules. We decide this later (see open questions in PROJECT_KNOWLEDGE.md).
