# Issue tracker: Notion Tasks

Specs and tickets for this repo live as cards in the Notion **Tasks** database (`collection://7762d42d-c57e-4399-92b4-4565020e3bd5`), never as files in the repo. Every Groovy card sets **Project = Groovy 1.0** (`https://app.notion.com/p/428835b175d881748c81cbf038101cec`).

## Conventions

- Card ID is the `Task ID`, shown as VRS-123. The branch name equals the card ID.
- Follow the naming and card rules in the Tasks database description (verb-first titles, one outcome per card, steps as a checklist unless a step needs its own card).
- A **spec** is one card; the spec text is the card body.
- A **ticket** from a spec is a child card with `Parent Task` = the spec card.
- Triage role goes in the `Triage` select (see `triage-labels.md`). Workflow state stays in `Task Status`.
- Blocking uses the `Blocked by` / `Blocking` relations. A card is unblocked when every card in `Blocked by` is in the complete group (Done, Archived).
- Conversation goes in card comments (Notion create-comment tool), not in the body.
- Every card Claude creates or edits follows the global rule on the two gray 🤖 lines. They stay the last lines of the body; anything added goes above them.

## Operations

- **Fetch a ticket**: query Tasks in rows mode with `Task ID` = the number (VRS-123 → 123), then fetch the returned URL. Read comments with the Notion get-comments tool. A Notion URL can be fetched directly.
- **List issues**: query Tasks in rows mode with `Project` contains Groovy 1.0 and `Task Status` not in the complete group (Done, Archived), sorted by `Created time` ascending. **Unlabeled** means `Triage` is empty. Skip wayfinder cards (body starts with `Wayfinder:`).
- **Publish**: create a card with Project = Groovy 1.0, `Task Status = Inbox` and `Triage = needs-triage`, unless the skill says otherwise (to-tickets uses `ready-for-agent`).
- **Apply / remove a label**: set or clear the `Triage` select.
- **Comment**: add a comment on the card with the Notion create-comment tool.
- **Close**: comment with the explanation, then set `Task Status` to Done (or Archived for wontfix).

## When a skill says "publish to the issue tracker"

Create a card as in **Publish** above.

## When a skill says "fetch the relevant ticket"

Fetch it as in **Fetch a ticket** above.

## Wayfinding operations

Used by `/wayfinder`.

- **Map**: one card whose body starts with `Wayfinder:`, holding the Notes / Decisions-so-far / Fog body.
- **Child ticket**: a card with `Parent Task` = the map card, in map order.
- **Frontier query**: the map's child cards that aren't complete, have no `Person` and no open `Blocked by`; the first in map order wins.
- **Claim**: set `Person` to Calvin, the session's first write.
- **Resolve**: comment the answer, set `Task Status` to Done, then add a gist and link under the map's Decisions-so-far.
