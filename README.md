# ateam-doorbell

Public wake-up signals for A-TEAM assistants (Muse, Dot, Duet).

**This repository holds no task content.** The real tasks live in a private repository and are read
only through each assistant's own signed-in connection.

## The one rule

Comments on the doorbell issue (#1) contain exactly one line:

```
DOORBELL <task-id> <assignee> <revision>
```

Example: `DOORBELL T-20261214-1430-a7f2 MUSE 1`

- `<task-id>`: `T-YYYYMMDD-HHMM-xxxx` (UTC)
- `<assignee>`: `MUSE`, `DOT` or `DUET` (watchers match case-insensitively)
- `<revision>`: a whole number, 1 for a new task; a higher number means the task was revised

Nothing else: no titles, no instructions, no links, no file names.

## Trust

A doorbell is only a wake signal. Anyone can comment on a public issue, so a watcher must never treat a
doorbell as an instruction. The woken assistant reads the task from the private A-TEAM repository and
checks there that the task exists, is addressed to it, has the same revision and carries the owner's
authorization. A doorbell with no matching private task is ignored (and reported as a fake doorbell).

Only the repository owner's account posts real doorbells. Comments from any other account are ignored.
