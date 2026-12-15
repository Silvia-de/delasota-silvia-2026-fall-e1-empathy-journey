# Empathy Journey

Empathy Journey is a practice site for thinking through everyday situations with other people. A visitor reads one of 28 scenarios, compares two human perspectives (A and B), reads an AI suggestion (Option C) and, once signed in, writes their own reflection (Option D). Saved reflections appear on the visitor's User Dashboard.

This README is for a developer who has never seen the product and needs to build it from what is here. It has two parts: the handoff specification, then an account of working with AI on this project.

- **Design and prototype:** Framer project "D Silvia - Empathy Journey" (E1Fa26 team)
- **Published site:** <https://empathyjourney.framer.website/>
- **Backend:** Convex project `delasota-silvia-2026-fall-e1-empathy-journey`
- **Documentation:** Notion, Project Documentation [Dec 19]

---

## Part 1. Handoff specification

### How the product is built

There are three layers, and each kind of content lives in one of them:

| Layer | What lives there |
|---|---|
| Framer CMS (content written in advance) | Scenarios (28), Reflection Questions (28), Perspective Answers A and B (56), sample Community posts |
| Convex (data people create while using the site) | User accounts, profiles, saved reflections, scenarios people create |
| Framer canvas | Pages, components and their states |

The 28 scenarios are grouped into four categories: School and Work Collaboration, Relationship Tensions, Unclear Communication, and Racial and Cultural Tensions. Each scenario's slug from the CMS is the stable id that links Convex records back to a scenario.

### Pages

| Page | Path | Purpose |
|---|---|---|
| Home | `/` | Welcome, breathing logo, "Begin Your Journey" |
| Sign Up | `/sign-up` | Create an account (name, optional nickname, password) |
| Sign In | `/sign-in` | Return to an account; goes to User Dashboard |
| User Dashboard | `/user-dashboard` | Recent reflections as Result Cards |
| User Profile | `/user-profile` | Personal and privacy choices |
| Scenarios | `/scenarios` | Four category lists, search by title, "Create a Scenario" button |
| Work on Scenario | `/scenarios/:slug` | Scenario, Options A–D, save a reflection |
| Create a Scenario | `/scenarios/create` | A visitor adds their own scenario |
| Community Discussions | `/community-discussions` | Anonymous responses (sample content only) |
| Community | `/community` | Draft page, not in navigation |
| User Accounts | `/user-accounts` | Draft page, not in navigation (to be removed) |

### Components and their states

| Component | States / variants | Data it expects |
|---|---|---|
| Scenario Template | Default, Tablet, Mobile | Scenario fields from the CMS (picture, title, description, reflection question) |
| Perspective Card | Default, selected | Perspective text from the CMS |
| A/B Choice | None, A selected, B selected | Only one of A or B can be selected at a time |
| OptionC (AI suggestion) | Normal (green), Loading ("Thinking of another perspective…", blue), Refusal (neutral grey), Error (pink), Guest states | Suggestion text; always labelled "AI suggestion" and framed as one possible view, not the right answer |
| Option D (your reflection) | Signed in (text box), Guest (locked, grey, "Create an account to write your own reflection") | Text typed by the visitor |
| Submit Button | Default, Loading, Success, Error | Form state |
| Result Card | Default, Hover, AI suggestion | Reflection, Scenario and time (shown as relative time, e.g. "2 days ago"), Source |
| Prompt Suggestion | Default, Hover, Selected | Chips such as "Maybe they felt…" on Create a Scenario |
| Nav Header | Desktop, Phone (hamburger menu) | Links to Home, Scenarios, Community Discussions, User Profile; Sign out |
| Button | Blue (primary), White (secondary), Hover states | Label |
| Breathing Logo (code component) | Animated | Three translucent circles (blue, pink, green) that expand and contract with "Breathe in" / "Breathe out" |

**Color rules:** blue for main actions, pink only for errors, neutral grey for an AI refusal so a refusal never feels like a mistake. One typeface: Inter.

### Access rules

- Guests can read any scenario and see the first AI suggestion.
- Guests cannot write in Option D or save a reflection; they are invited to create an account.
- Registered users can save reflections, which appear on their own dashboard.
- Registered users get three AI suggestions a day. In the prototype this is shown as fixed text ("3 AI suggestions left today") and is not enforced.

### Convex connections

Framer forms send their fields to Convex HTTP routes at `https://tremendous-mole-953.convex.site`:

| Route | Used by (Framer screen) | What it does |
|---|---|---|
| `/signup` | Sign Up form | Creates a user account |
| `/signin` | Sign In form | Signs a user in |
| `/profile` | User Profile form | Saves profile and privacy choices |
| `/reflection` | Work on Scenario (Options form) | Saves a visitor's reflection |
| `/scenario` | Create a Scenario form | Saves a scenario a visitor creates |

Two code components read and write Convex directly with the Convex browser client:

| Function | Used by | What it does |
|---|---|---|
| `scenarios:create` (mutation) | LiveScenarios component | Adds a shared scenario |
| `scenarios:listShared` (query) | ScenarioFeed and LiveScenarios components | Lists scenarios shared with the community, live |

### Convex tables

| Table | Fields |
|---|---|
| `reflections` | `choice`, `ownIdea`, `scenarioSlug`, `scenarioTitle` |
| `scenarios` | `consentAI`, `consentStore`, `description`, `optionA`, `optionB`, `question`, `setting`, `title`, `visibility` |
| `users` | `allowAnonymousSharing`, `displayName`, `email`, `keepReflectionsPrivate`, `lastSignInAt`, `name`, `nickname`, `perspective`, `profileUpdatedAt`, `reason`, `reflectionStyle`, `saveProgress`, `saveReflection` |

Every table also has `_id` and `_creationTime`, which Convex adds automatically.

### Known limits and edge cases

These are things a developer would not know from looking at the screens:

1. **Signed-in state is browser-only.** The SessionOverrides code (`withSessionOnSubmit`, `withGuestLock`, `withSignOut`) remembers in the browser whether someone has signed in, to lock or unlock Option D. It does not wait for Convex to confirm the account, so anyone could set it by hand. It is a demo signal, not security. A real build must have Convex verify the user.
2. **Each reflection must stay with its owner.** This has not yet been tested with two different accounts.
3. **The AI suggestion is stored text, not a live model.** It is read from the Scenarios CMS collection. No model is called, so there is no API key and no per-use cost.
4. **Corrections can't be saved yet.** Because the suggestion lives in the CMS, a visitor's correction (for example, "this suggestion got it wrong") cannot be stored next to it. A Convex "AI Suggestions" table with the exact text shown, its status and a correction note would fix this.
5. **The three-a-day limit is not enforced.** It is shown as fixed text only.
6. **The User Accounts CMS collection should be removed.** It holds 20 sample users from an earlier stage; accounts now belong in Convex. Check that no real password is typed into it.
7. **Community is sample content.** It was left out of the first working path on purpose. If it opens, someone has to moderate posts.

---

## Part 2. What I asked AI to build, what came back wrong, and which edge cases surfaced

### What I asked AI to build

- Drafts of the 28 scenarios and 56 perspectives, which I then edited one by one.
- Framer components and their states: OptionC, Option D, A/B Choice, Result Card, Prompt Suggestion, Nav Header with a phone hamburger menu, and the Scenarios search.
- The Breathing Logo code component.
- The connections from Framer forms to Convex, and the guest/signed-in session overrides.

### What came back wrong

- **An empathy score.** In week 1, AI suggested scoring empathy. I rejected it, because the product is about reflection, not winning.
- **Password fields that were really email fields.** On Sign Up, both password boxes were copies of the email box: labelled "Email" and requiring an @ sign. Fixed to "Password" and "Confirm password".
- **A locked box that wasn't locked.** Tapping the guest Option D switched it to the writable "selected" state. Fixed by removing the tap and its buttons.
- **A code override that didn't work.** For the A/B choice, a code override failed; a simple three-variant component worked instead.
- **Duplicate buttons.** One branch had two identical blue "create an account" buttons for guests. Fixed to one.
- **"(check this)" marks.** AI-generated documentation came with uncertainty marks that I had to check and clear myself.
- **A redesign I rejected.** An AI redesign of the Home page hid the Breathing Logo, so I kept the original.

### Edge cases that surfaced

- A guest trying to write in Option D.
- A guest pressing "Try another" on the AI suggestion (they see "Thinking…" and then an invitation to create an account).
- The AI declining to answer (grey refusal state) and the AI request failing (pink error state).
- An AI suggestion that misreads the situation; the visitor keeps their own view and writes it in Option D.
- Too many "create an account" invitations on one page, which felt pushy, so I reduced them.
- Signed-in state that can be faked in the browser (see Known limits, item 1).
