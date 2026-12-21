# Daily upload rules

`upload_plan.json` lists every video in `videos/` with its title, description, tags and planned publish time (UK).

Each day: list the channel's videos, treat a plan entry as already uploaded if any channel video title
contains one of its `match` phrases (case-insensitive, ignoring punctuation and "#shorts"), or matches its
`title`. Upload the first entry (lowest `n`) that is not on the channel yet, using its raw GitHub URL.
Video 1 (sneeze) and 20 (pizza, not in this folder yet) are skipped.
