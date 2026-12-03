# AI suggested campaigns

A page that suggests campaigns to send today, based on past campaigns and how
contacts have actually engaged. Contacts are grouped into audiences (Most
engagement, New subscribers, Slipping away, Cold contacts, Never opened) and
each one gets suggestions with the numbers behind them.

Dismissing a suggestion offers a different angle for the same audience.
Accepting one creates a draft campaign and opens it.

Built as a feature prototype for an email marketing platform.

No AI model is called, so it costs nothing to run. The suggestions come from a
rules engine (`app/services/suggestion_generator.rb`) that measures real
engagement and fills in authored copy. Swapping in a model would mean building
a prompt from those same measured facts.

## Running it

Rails serves JSON. Vite serves the interface and proxies `/api` to Rails, so
there is no CORS setup.

```bash
bin/rails db:prepare
bin/rails db:seed        # 1,200 contacts, 14 campaigns, ~13,600 deliveries
bin/rails server         # :3000, API only
```

```bash
cd frontend
npm install
npm run dev              # :5173, open this one
```

Open <http://localhost:5173>.

Reset the demo data at any time with `bin/rails db:seed`.

## Try it over MCP

The same feature is exposed over MCP, so an agent can ask what is worth sending
without opening the page. This guide is also in the app itself, under
**Learning Center** in the navigation.

**1. Connect**

```bash
claude mcp add --transport http campaign-suggestions http://localhost:3000/mcp
```

Runs locally, so start Rails first. Works in Claude Code, Claude Desktop, or any
MCP client. No account, no key.

**2. Ask "What can I send today?"**

You get the five audiences. Each one states the rule used to select it, how many
people it holds, the measured fact behind the recommendation, and the other
angles held back for that audience.

**3. Try "Draft the one for slipping away"**

Creates a real draft campaign and closes that audience, because one campaign per
audience is the point. You can draft a held-back angle directly by id; there is
no need to dismiss your way down to it.

**4. Try "Send it"**

It will not, and it will tell you why. Drafting is where this stops. Sending is a
separate approval a person performs in the platform after reviewing the audience and
the copy, so there is deliberately no tool here that can send.

**5. Try "Not that one"**

Dismisses the recommendation and promotes the next angle. Dismissing is
permanent, so it is for rejecting an idea rather than browsing.

Three tools: `suggest_campaigns`, `dismiss_suggestion`,
`draft_campaign`.

## Deploying

Rails serves the built SPA, so it deploys as a single app. The Docker build
compiles the frontend and bakes the seeded database into the image.

Deployed on Render's free tier from `render.yaml`: in Render, **New → Blueprint**,
pick this repo, **Apply**. It sleeps after 15 idle minutes and takes about a
minute to wake. The disk resets on every wake, which returns the demo to its
seeded state.

Run **one instance only**. The SQLite database ships inside the image, so two
instances means two independent copies.

Seeded dates are relative to build time, so redeploy to refresh them.

## Tests

```bash
bin/rails test test/models/
```

Covers the audience definitions, the suggestion generator and the draft
behaviour.

## Layout

```
app/models/audience_segment.rb        the five audience definitions
app/services/suggestion_generator.rb  builds suggestions from the data
app/controllers/api/                  JSON API
db/seeds.rb                           demo data, fixed RNG so it is repeatable
frontend/src/assets/                  Tailwind 4 tokens and component CSS
frontend/src/components/              Vue 3 components
```

## Notes

- Vue 3, Vite, Tailwind CSS 4 with CSS-first config. No `tailwind.config.js`;
  tokens are in `frontend/src/assets/theme.css` under `@theme`.
- Vite is pinned to 6.x because Vite 7 needs Node 20.19 or newer.
- Minitest is pinned to 5.x because Rails 7.2's test runner is incompatible
  with Minitest 6.
- `Delivery` holds per-recipient opens and clicks. Without it the audiences
  cannot be computed.
- Suggestion copy is written in `SuggestionGenerator`; the numbers in it are
  computed from the data. Swapping in a model call means replacing the authored
  angles with a request built from the same facts.
- The campaign screen you land on after drafting is a placeholder. That
  surface already exists in the platform.
- Regeneration is manual here: the seed builds the suggestions and the Rebuild
  button recomputes them. In production this would run nightly, early enough
  that the brief is fresh when the day starts, plus on events that move the
  audiences: a campaign finishing its send, a contact import completing.
  Decisions already survive a rebuild, so automating it is safe. Anything
  dismissed, drafted or superseded is preserved rather than resurrected.
