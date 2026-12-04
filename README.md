# ppl-checklist

Private checklist cards for the `ppl` plugin's checking agents. This repository is the knowledge; the plugin is only the machinery.

The plugin mounts this repository as a git submodule at `checklists/` in its own root. The card format is defined in the plugin at `resources/checklist-format.md`.

## Layout

`<agent>/<folder>/<card>.md`

Folders under one agent are split along a single axis so that every card has exactly one home. Technology (HTTP, database, messaging) is never the axis: that is what a card's trigger is for.

### golem (robustness): by what goes wrong

| Folder | What has to happen for the failure to show |
|---|---|
| `slow-or-down/` | The other side is slow or not there |
| `partial/` | The work stopped partway |
| `repeated/` | The same work ran twice |
| `concurrent/` | Two ran at the same time |
| `always/` | Nothing: it is wrong whenever it runs, whether it fails outright or does something other than the agreed specification, though it compiles and mocked tests pass |

Folders to add when the first card needs them: `bad-input/` (input nobody expected arrived).

A card that seems to fit two folders is asking about two failures: split it into two cards.

### salamander (performance): by what is wasted

| Folder | The waste |
|---|---|
| `round-trips/` | Going back too many times: queries or external calls |
| `data-volume/` | Reading more than is needed |
| `repeated-work/` | Producing the same result again |

Folders to add when the first card needs them: `held-resources/` (a connection or lock held too long).

### gargoyle (convention): by what makes the next person get it wrong

| Folder | Why the next person slips |
|---|---|
| `misleading/` | It says something that is not so |
| `unverified/` | The tests were trusted to guard it and do not |

Folders to add when the first card needs them: `redundant/` (the same thing exists in two places, and only one gets changed), `inconsistent/` (it differs from its neighbors, so it behaves unlike what one expects).

## Approval

A card with a `level:` line in its front matter has been approved by a human. A card without one is a draft.
