# Frontend Architecture

Rational Health is a single-page web application built with React and TypeScript. This page
describes the parts of the frontend you can see as a user — the Lessons, Calculators, Advisor
and scanning screens, and how sign-in works — and how they fit together.

## How the app is layered

The frontend follows a deliberate layering rule: **functional logic lives predominantly outside
React**, in a framework-free core, and the user interface is a thin layer on top of it.
Calculator formulas, scan parsing, chat-thread storage and auth state sit in plain TypeScript
modules with small state stores, so they can be unit-tested without rendering a page — and so
the exact same calculation code can run on the server inside the Advisor (see the
[Agentic AI Architecture](Agentic-AI-Architecture)).

```mermaid
flowchart TD
    UI["Pages and components<br/>(React UI)"] --> Core["Core logic<br/>(calculators, scans, chat, auth)"]
    Core --> Stores["Client state stores"]
    Core --> Local["Browser storage<br/>(on your device)"]
    Core --> API["API clients"]
    API --> Functions["Backend functions<br/>(Netlify)"]
    UI --> Auth["Sign-in<br/>(Supabase Auth)"]
    Auth --> Core
```

Public pages (the landing page and the calculators) load without signing in, and heavy
features load as separate code chunks rather than all upfront, which keeps the first paint
fast. Signed-in features sit behind a route guard, and the Advisor and scanning screens
additionally require Premium. Those backend-backed features also verify your session and
plan on the server for every request (see [Backend Architecture](Backend-Architecture)).

## Module: Lessons

The Learn section is a catalogue of bite-size lessons plus a reader for each one, available
to signed-in members. Two details matter for the rest of the system:

- **Lesson pages load with Learn.** Lesson content is part of the Learn section rather than
  the landing page or calculators, keeping public pages light.
- **A build-time catalogue feeds the Advisor.** When the app is built, every lesson is
  catalogued into a small index for the server (its address, title and a one-line summary).
  That index becomes the Advisor's table of contents, and the Advisor retrieves the relevant
  lesson text when needed rather than receiving the entire course up front. The mechanics
  are covered in the [Agentic AI Architecture](Agentic-AI-Architecture).

Your reading progress is kept on your device (see
[Data Retention and Privacy](Data-Retention-and-Privacy)).

## Module: Calculators

The Tools section offers a set of focused calculators:

- **BMI** — body mass index from height and weight.
- **TDEE** — your total daily energy expenditure, starting from the energy you burn at rest.
- **Protein intake** — a daily protein target from body weight and activity level.
- **Calorie deficit** — turn a monthly fat-loss goal into a safe daily calorie budget.
- **Water intake** — a daily fluid target from body weight, exercise and calorie intake.
- **Food calories** — estimate a food's calories from the macronutrients on its label.

Each calculator is a form over the same framework-free core that powers the Advisor's
calculator tools, so the underlying number agrees between the page and chat. Inputs are
validated and every result is bounded by safety rules: if a combination would produce an
unsafe target, the calculator explains why instead of returning a dangerous number.

## Module: Rational Advisor (chat UI)

The Advisor is a chat page with a thread list, a message composer, and streamed replies. Two
user-visible details reflect the backend design:

- **Tool calls are shown, not hidden.** When the Advisor reads a lesson, runs a calculation,
  or searches the web to answer you, a small pill appears in the transcript saying what it
  did. You can always see whether an answer came from a lesson, a verified calculation, or
  the live web.
- **Conversations are stored on your device.** Threads persist in the browser (see
  [Data Retention and Privacy](Data-Retention-and-Privacy)) and are not stored as chat
  history in our account database. Your messages are sent to the Advisor service to produce
  each reply, and operational tool traces may be retained for debugging.

## Module: Sign-in with Supabase

Accounts are handled by [Supabase](https://supabase.com/) Auth. There are no passwords:

- **Continue with Google** — one click, handled by Google and handed back to the app.
- **Email sign-in link** — enter your email, receive a sign-in link, open it on this device
  to finish. No code to type.

Before signing in, you tick a short health confirmation (that you do not have certain chronic
conditions whose nutrition needs differ) — a guardrail, not a medical screening. After
sign-in you land on the page you were headed to. Your session is kept in this browser and
sent with protected backend requests, which re-check your plan rather than trusting the page
(see [Backend Architecture](Backend-Architecture)). Treat a shared or unlocked browser
profile as signed in, and sign out when you finish.

## See also

- [About the Project](About-the-Project)
- [Backend Architecture](Backend-Architecture)
- [Agentic AI Architecture](Agentic-AI-Architecture)
- [Data Retention and Privacy](Data-Retention-and-Privacy)
