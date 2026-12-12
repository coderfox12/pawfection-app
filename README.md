# Pawfection App

> **Know what your dog can eat.**

Pawfection is an app that guides owners of allergic dogs through an elimination diet. At the end, they get a clear list: what their dog can eat, and what it can’t.

This is a student project (TU Darmstadt, *Digital Business Models*, Group 5). The repository is in an early phase: there is no app code yet.

## Goal of this repository

**Build a demo of the app that we can show live in our next presentation.** For one dog (Bella), the demo shows how the guided test works – with real inputs. It must look like a real app. Publishing in the App Store or Google Play is not planned for now.

Details: [docs/product/demo-mode.md](docs/product/demo-mode.md)

## Where to start

| Read this | Why |
|---|---|
| [PROJECT_KNOWLEDGE.md](PROJECT_KNOWLEDGE.md) | The business idea, the numbers and the decisions from our presentations. **Read this first.** |
| [docs/product/demo-mode.md](docs/product/demo-mode.md) | **What we build now:** the demo for the presentation, scene by scene. |
| [docs/product/test-logic.md](docs/product/test-logic.md) | The rules of the test: phases, when which food is added, how we measure. Based on vet studies. |
| [docs/product/mvp-scope.md](docs/product/mvp-scope.md) | The full product idea for step 1 (for later). |
| [docs/decisions/0001-tech-stack.md](docs/decisions/0001-tech-stack.md) | Which technology we use and why. |
| [CONTRIBUTING.md](CONTRIBUTING.md) | How we work together in this repository. |

## What the app does (step 1 / MVP)

1. **Start:** The owner creates a profile for the dog and scans the old food. The app suggests a new protein and a new side (for example horse and millet).
2. **Elimination phase (up to 8 weeks):** The dog eats only these two ingredients plus a protein-free nutrient premix. The owner fills in a short diary every day (about 30 seconds).
3. **Provocation (up to 14 days):** The old food comes back. Only if the dog gets worse, and better again on the diet, is it a food allergy.
4. **Single ingredients:** One ingredient at a time, up to 14 days each. The diary shows if the dog reacts.
5. **Result:** A list of tolerated and not-tolerated ingredients, and a report for the vet.

The full rules: [docs/product/test-logic.md](docs/product/test-logic.md)

Main tabs: **Today · Diary · List · Report**

Later (step 2), the list feeds a configurator for a custom food mix.

## Tech stack (proposal)

- **App:** [Expo](https://docs.expo.dev/) (React Native) with TypeScript – one codebase for iPhone, Android and the browser. It looks like a native app, and a store release stays possible later.
- **Data in the demo:** local demo data only, so the demo works without internet.
- **Backend (later, optional):** [Supabase](https://supabase.com/docs) – only if we need real accounts or shared data.

Details and reasons: [docs/decisions/0001-tech-stack.md](docs/decisions/0001-tech-stack.md).

## Planned repository structure

```
pawfection-app/
├── app/                  # Expo app (screens, components) – not created yet
├── docs/
│   ├── decisions/        # Important technical decisions (one file each)
│   └── product/          # Demo mode, product scope, screens
├── .github/              # Pull request template
├── PROJECT_KNOWLEDGE.md  # Business knowledge – read first
├── CONTRIBUTING.md       # How we work
└── README.md
```

## Language

Everything in this repository is in **English**: code, comments, commit messages, pull requests and documents. Please write short, simple sentences so everyone in the team can follow.

## Important

- This repository is **public** for now. **Never commit passwords, API keys or `.env` files.**
- Pawfection does **not** diagnose. The app guides a test plan that a vet has checked.

## License

No license yet. All rights reserved by the Pawfection team.
