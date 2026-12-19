# Empathy Journey

Empathy Journey is a practice site for thinking through everyday situations with other people. In this README, a user is someone who has an account and is signed in, and a guest is someone who is not. Both can read one of 35 scenarios, compare two human perspectives (A and B) and read an AI suggestion (Option C). Users can also write their own reflection (Option D), which appears on their User Dashboard.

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
| Framer CMS (content written in advance) | Scenarios (35), Reflection Questions (35), Perspective Answers A and B (56, for the first 28 scenarios; the 7 Self-Empathy scenarios keep their A and B text in the Scenarios collection itself), sample AI suggestions shown to guests |
| Convex (data people create while using the site) | User accounts, profiles, saved reflections (with the exact AI suggestion when Option C is chosen), scenarios people create, perspectives people add |
| Framer canvas | Pages, components and their states |

The 35 scenarios are grouped into five categories of seven: School and Work Collaboration, Relationship Tensions, Unclear Communication, Racial and Cultural Tensions, and Self-Empathy. Each scenario's slug from the CMS is the stable id that links Convex records back to a scenario.

### Pages

| Page | Path | Purpose |
|---|---|---|
| Home | `/` | Welcome, breathing logo, "Begin Your Journey" |
| Sign Up | `/sign-up` | Create an account (name, optional nickname, email, password) |
| Sign In | `/sign-in` | Return to an account; goes to User Dashboard |
| User Profile | `/user-profile` | Personal and privacy choices |
| Scenarios | `/scenarios` | Five category lists, search by title, "Create a Scenario" button |
| Work on Scenario | `/scenarios/:slug` | Scenario, Options A–D, save a reflection |
| Create a Scenario | `/scenarios/create` | A user adds their own scenario |
| User Dashboard | `/user-dashboard` | The user's recent reflections and scenarios, shown by the MyActivity component |
| Community Discussions | `/community-discussions` | Anonymous perspectives on scenarios shared with the community |

The draft pages Community and User Accounts were removed (December 17).

### Components and their states

| Component | States / variants | Data it expects |
|---|---|---|
| Scenario Template | Default, Tablet, Mobile | Scenario fields from the CMS (picture, title, description, reflection question) |
| Perspective Card | Default, selected | Perspective text from the CMS |
| A/B Choice | None, A selected, B selected | Only one of A or B can be selected at a time |
| OptionC (AI suggestion) | Normal (green), Loading ("Thinking of another perspective…", blue), Refusal (neutral grey), Error (pink, "Try again"), All used, Guest states | Suggestion text from the live AI, or the stored sample for guests; always labelled "AI suggestion" and framed as one possible view, not the right answer |
| Option D (your reflection) | Signed in (text box), Guest (locked, grey, "Create an account to write your own reflection") | Text typed by the user |
| Submit Button | Default, Loading, Success, Error | Form state |
| Result Card | Default, Hover, AI suggestion | Reflection, Scenario and time (shown as relative time, e.g. "2 days ago"), Source |
| Prompt Suggestion | Default, Hover, Selected | Chips such as "Maybe they felt…" on Create a Scenario |
| Nav Header | Desktop, Phone (hamburger menu) | Links to Home, Scenarios, Community Discussions, User Profile; Sign out |
| Button | Blue (primary), White (secondary), Hover states | Label |
| Breathing Logo (code component) | Animated | Three translucent circles (blue, pink, green) that expand and contract with "Breathe in" / "Breathe out" |

**Color rules:** blue for main actions, pink only for errors, neutral grey for an AI refusal so a refusal never feels like a mistake. One typeface: Inter.

### Access rules

- Guests can read any scenario and see a stored sample AI suggestion.
- Guests cannot choose A or B, write in Option D or save a reflection; they are invited to create an account.
- Guests cannot open User Profile, User Dashboard, Create a Scenario or Community Discussions; these pages ask them to sign in or create an account.
- Users can save reflections, which appear on their own dashboard.
- Users get three live AI suggestions a day. The count is kept in the browser and shown as "2 more AI suggestions for today · resets tomorrow".

### Convex connections

Framer forms send their fields to Convex HTTP routes at `https://tremendous-mole-953.convex.site`:

| Route | Used by (Framer screen) | What it does |
|---|---|---|
| `/signup` | Sign Up form | Creates a user account |
| `/signin` | Sign In form | Signs a user in |
| `/profile` | User Profile form | Saves profile and privacy choices |
| `/reflection` | Work on Scenario (Options form) | Saves a user's reflection |
| `/scenario` | Create a Scenario form | Saves a scenario a user creates |

Community Discussions has no Framer form. Its "Write your perspective" box is part of the ScenarioFeed code component, which saves the perspective to Convex directly (see the next table).

Code components read and write Convex directly:

| Function | Used by | What it does |
|---|---|---|
| `ai:suggestPerspective` (action) | AIOptionC component | Calls the AI model with the scenario's title, description, question and the suggestions already shown; returns a perspective, a refusal or an error |
| `reflections:listMine`, `scenarios:listMine`, `perspectives:listMine` (queries) | MyActivity component (User Dashboard) | Lists the user's own records, by email |
| `profile:getMine` (query) | ProfileLoader component | Fills the User Profile with saved choices |
| `scenarios:listShared` (query) | ScenarioFeed component (Community Discussions) | Lists scenarios shared with the community, live |
| `perspectives:list` (query), `perspectives:add` (mutation) | ScenarioFeed component (Community Discussions) | Shows the perspectives on each shared scenario, and saves a new one when a user writes in "Write your perspective"; only users can add |

### Convex tables

| Table | Fields |
|---|---|
| `reflections` | `aiSuggestion`, `choice`, `ownIdea`, `ownerEmail`, `ownerName`, `scenarioSlug`, `scenarioTitle`, `userId` |
| `scenarios` | `consentAI`, `consentStore`, `description`, `optionA`, `optionB`, `ownerEmail`, `question`, `setting`, `title`, `visibility` |
| `users` | `allowAnonymousSharing`, `displayName`, `email`, `keepReflectionsPrivate`, `lastSignInAt`, `name`, `nickname`, `perspective`, `profileUpdatedAt`, `reason`, `reflectionStyle`, `saveProgress`, `saveReflections` |
| `perspectives` | `nickname`, `ownerEmail`, `scenarioId`, `text` |

Every table also has `_id` and `_creationTime`, which Convex adds automatically. No password is stored in any table.

### Known limits and edge cases

These are things a developer would not know from looking at the screens:

1. **Signed-in state is browser-only.** The SessionOverrides code remembers in the browser whether someone has signed in, to lock or unlock Option D. It does not wait for Convex to confirm the account, so anyone could set it by hand. It is a demo signal, not security. A real build must have Convex verify the user.
2. **Reflections are read by the email kept in the browser.** A user sees only their own, but because that email is not verified, this is not secure.
3. **The AI suggestion is live for users.** Option C calls a model through the Convex action `ai:suggestPerspective`, so the API key stays in Convex and each suggestion has a small cost. Guests see a stored sample from the Scenarios CMS collection and do not call the model.
4. **The three-a-day limit is counted in the browser.** It can be reset by clearing the browser; a real build should count it in Convex.
5. **Corrections can't be saved yet.** The AI suggestion a user picks is saved word for word in `reflections.aiSuggestion`, but a correction note (for example, "Silence doesn't prove anger") has nowhere to go yet. A corrections table, linked to the exact AI text it answers, would fix this.
6. **`scenarioSlug` is not filled in yet.** Reflections are linked by `scenarioTitle` instead.
7. **The User Accounts CMS collection should be removed.** It holds 20 sample users from an earlier stage; accounts now belong in Convex. Check that no real password is typed into it.
8. **Community Discussions is designed for later.** If it opens to everyone, someone has to moderate posts.

---

## Part 2. What I asked AI to build, what came back wrong, and which edge cases surfaced

### What I asked AI to build

- Drafts of the 28 scenarios and 56 perspectives, which I then edited one by one.
- Framer components and their states: OptionC, Option D, A/B Choice, Result Card, Prompt Suggestion, Nav Header with a phone hamburger menu, and the Scenarios search.
- The Breathing Logo code component.
- The connections from Framer forms to Convex, and the guest/signed-in session overrides.
- The live AI suggestion in Option C, and the User Dashboard reading real reflections from Convex.

### What came back wrong

- **An empathy score.** In week 1, AI suggested scoring empathy. I rejected it, because the product is about reflection, not winning.
- **Password fields that were really email fields.** On Sign Up, both password boxes were copies of the email box: labelled "Email" and requiring an @ sign. Fixed to "Password" and "Confirm password".
- **A locked box that wasn't locked.** Tapping the guest Option D switched it to the writable "selected" state. Fixed by removing the tap and its buttons.
- **A code override that didn't work.** For the A/B choice, a code override failed; a simple three-variant component worked instead.
- **Duplicate buttons.** One branch had two identical blue "create an account" buttons for guests. Fixed to one.
- **Bugs only the data showed.** Every reflection where someone chose Option C was saved as Option D, and the Sign In password box was named "Name", so the password was saved as the person's name. The pages looked fine; the Convex rows showed the truth. Both fixed.
- **"(check this)" marks.** AI-generated documentation came with uncertainty marks that I had to check and clear myself.
- **Documentation that no longer matched the site.** AI wrote "Convex Auth" when sign-in is a mock, said Option C was not live AI after it was, and described a "Not helpful" button I had removed. I caught each one by comparing the text with the site.
- **A redesign I rejected.** An AI redesign of the Home page hid the Breathing Logo, so I kept the original.

### Edge cases that surfaced

- A guest trying to write in Option D.
- A guest pressing "Try another" on the AI suggestion (they see "Thinking…" and then an invitation to create an account).
- The AI declining to answer (grey refusal state) and the AI request failing (pink error state).
- A user using all three AI suggestions for the day ("All used" state).
- An AI suggestion that misreads the situation; the user keeps their own view and writes it in Option D.
- Too many "create an account" invitations on one page, which felt pushy, so I reduced them.
- Signed-in state that can be faked in the browser (see Known limits, item 1).
