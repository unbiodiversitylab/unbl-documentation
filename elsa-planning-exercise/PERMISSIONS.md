# Permissions for the ELSA planning exercise

The exercise page (`docs/elsa/planning_exercise*.md`) adapts the *Conservation
Planning Exercise* created by Trevor Wiens, Apropos Information Systems Inc.,
hosted by PacMARA and The University of Queensland at
<https://marxansolutions.org/getting-started/>.

**It stays unpublished until every row below is received.** While any ☐ is left
in this file, `scripts/check_docs.py` fails if the page is removed from
`draft_docs` in `mkdocs.yml`, or if the original grid data is added.

When an approval arrives, replace both ☐ in that row with the date, and note the
contact and what was agreed. Keep the correspondence on file.

| Party | Role | Contact | Requested | Received | Scope agreed |
| --- | --- | --- | --- | --- | --- |
| Trevor Wiens, Apropos Information Systems Inc. | Original creator | Now Louis toolkit (aproposinfosystems.com redirects there). No public email: use the form at louistoolkit.ca/en/contact/ (ask them to pass it to Trevor), phone 403-973-5901, or an introduction from the Marxan team | ☐ | ☐ | |
| PacMARA | Current host, training partner | via pacmara.org | ☐ | ☐ | |
| The University of Queensland | Current host | via the Marxan team | ☐ | ☐ | |
| Marxan team | Maintainers of marxansolutions.org | marxancloud@gmail.com | ☐ | ☐ | |

## What to ask

1. May UNDP/UNBL include an adapted version of the exercise in the ELSA
   documentation, in English, Spanish, French, Portuguese and Russian?
2. The adaptation uses our own invented grid and adds a second, ELSA-style tab
   (area-based targets per action, action zones, lock-in, weights). Is that fine
   as part of the same adapted exercise?
3. Would you like us to offer the original grid data as well? If so, may we
   reuse it, and could you share the source data, target rules, penalty factors,
   boundary settings and selected units for the published Marxan solutions?
4. What licence should apply to the adapted content and code?
5. How would you like to be credited, and which page should we link to?

## Credit text on the page

Current (all five languages):

> This exercise is adapted from the *Conservation Planning Exercise* created by
> Trevor Wiens, Apropos Information Systems Inc., and hosted by PacMARA and The
> University of Queensland at marxansolutions.org. The data on this page is
> invented for practice.

To add once approved: "Used and adapted with permission." Apply any wording the
creators ask for, in all five languages.

## Before publishing

1. All rows above are received; credit wording confirmed.
2. Remove the `draft_docs` lines from `mkdocs.yml`.
3. Add the links that wait for publication (they would break the build while the
   page is a draft): the ELSA index page, chapter 1 resources, chapter 5
   (boundary penalty factor and weights sections), and a What's new entry, all
   in five languages.
