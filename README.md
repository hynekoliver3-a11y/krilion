# krilion

An AI team for a digital products business, run from Claude Code.

## Use it

Open this repo in Claude Code and type one of these:

```
/assign maker Build a budget spreadsheet for freelancers, 5 tabs
/assign scout Is there demand for Notion templates for wedding planners?
/assign Launch my freelancer budget sheet
/assign designer Make a cover; copywriter Write the listing
/team
```

With no agent name, the lead picks who. `/team` shows who is doing what and what needs your OK.

| Agent | Give it |
|---|---|
| `scout` | Product ideas, demand, competitors, pricing |
| `maker` | The product: ebooks, templates, spreadsheets, courses |
| `designer` | Covers, mockups, listing and social images |
| `copywriter` | Sales pages, listings, emails, ad copy |
| `marketer` | Launch plans, posts, SEO, ads |
| `storekeeper` | Storefront, listings, checkout, delivery, policies |
| `support` | Customer replies, refunds, reviews, FAQs |
| `analyst` | Sales, profit, conversion, pricing decisions |

Fill in `business/profile.md` once; every agent reads it. Tasks are logged in `business/board.md` and finished work goes in `work/`.

Agents prepare work. Sending, publishing and spending wait for your yes.

To change an agent, edit its file in `.claude/agents/`. To add one, copy a file there, change `name` and `description`, and add it to the table above and to the list in `.claude/skills/assign/SKILL.md`.
