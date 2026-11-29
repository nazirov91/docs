# BeRocker Knowledge Base

The public help site for [BeRocker CRM](https://app.berocker.com), published with
[Mintlify](https://mintlify.com) at **https://help.berocker.com**.

## Structure

| Path | What is in it |
| --- | --- |
| `index.mdx`, `quickstart.mdx` | Landing page and the 7-step quickstart |
| `get-started/` | Tour of the CRM, the lead pipeline, the setup checklist |
| `onboarding/steps/` | The four first-week onboarding steps |
| `using/` | One page per screen: Inbox, Shipments, Follow up, Dispatch, Interactions, Carriers, Customers, Terminals, Accounting, Dashboard, AI Assistant, Tickets |
| `settings/` | One page per settings screen |
| `integrations/` | Phone/SMS, email, load boards, payments, the lead source API and MCP |
| `support/` | Contact details and troubleshooting |
| `images/app/`, `images/settings/` | Product screenshots, captured from the real app |
| `docs.json` | Navigation, theme and redirects |

## Editing

Content is MDX. Every page needs frontmatter with a `title` and a `description`:

```mdx
---
title: "Page title"
description: "One sentence that says what the page is for."
---
```

Do **not** add an `# H1` at the top of a page — Mintlify renders the frontmatter `title` as the
heading, and a second one duplicates it.

Adding a page means creating the `.mdx` file **and** listing it under the right group in
`docs.json`. A page that is not in `docs.json` is not reachable.

If you move or rename a page, add a `redirects` entry in `docs.json` so existing links keep working.

## Preview locally

```bash
npm i -g mint
mint dev
```

Then open http://localhost:3000.

Check links before you push:

```bash
mint broken-links
```

## Screenshots

Screenshots are captured from the real app in a BeRocker demo account (invented people and
shipments), never a real customer's account, in light mode, at a 1600-pixel-wide window. Keep them
consistent: same theme, same style, no personal information.

### The help-screenshot style (`images/help/`)

Every image in `images/help/` follows one style, chosen from research on screenshots in software
documentation:

| Choice | Why |
| --- | --- |
| A real screen, never a drawing | Manuals with screen captures were preferred over text-only manuals (Gellevij & van der Meij, 2002, *IEEE Transactions on Professional Communication* 45(2)). |
| Zoomed in to the one card, dialog or bar the step is about | Crop to what matters rather than the whole window (Unity documentation style guide, "Screenshot guidelines"). |
| 1–3 numbered blue callouts around the exact controls, with a matching caption under the image | Signaling (cues that point at what matters) improves learning (signaling-principle meta-analysis, Schneider et al., 2018, *Educational Research Review*). |
| The image sits right after the step it shows | Instructions next to the screen image they refer to help learners (van der Meij, 2000, *Journal of Computer Assisted Learning*). |
| Short steps, one idea per image | Breaking instructions into short segments helps (segmenting meta-analysis, Rey et al., 2019, *Educational Psychology Review* 31). |

Callouts are drawn in the brand blue (`#2B73FF`), on a white card with a soft shadow, so they read
in both light and dark mode. Each image is wrapped in `<Frame caption="1 … · 2 … · 3 …">` with
alt text that says what the screen shows.

Older screenshots live in `images/app/`, `images/settings/` and other folders. Annotated older
screenshots have an `-annotated` suffix.

## Publishing

Changes on the default branch deploy automatically through the Mintlify GitHub app.

## Keeping it accurate

When the product changes, the pages that most often need updating are:

- `settings/integrations.mdx` — when a provider is added or removed
- `settings/templates.mdx` — when a template event is added
- `get-started/lead-journey.mdx` and `using/shipments.mdx` — when a status or sub-filter changes
- `get-started/tour.mdx` — when the sidebar changes
