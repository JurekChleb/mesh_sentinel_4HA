# Triage Labels

The engineering skills speak in terms of five canonical triage roles. These are the label
strings actually used in this repo's issue tracker.

| Role | Label | Meaning |
| --- | --- | --- |
| `needs-triage` | `needs-triage` | Maintainer needs to evaluate this issue |
| `needs-info` | `needs-info` | Waiting on reporter for more information |
| `ready-for-agent` | `ready-for-agent` | Fully specified, ready for an AFK agent |
| `ready-for-human` | `ready-for-human` | Requires human implementation |
| `wontfix` | `wontfix` | Will not be actioned |

Role and label are deliberately identical: one vocabulary everywhere, nothing to translate.
Labels are created on demand — `gh label create <name>` the first time one is applied.
