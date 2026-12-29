---
type: issue
state: open
created: 2026-12-28T20:02:57Z
updated: 2026-12-28T20:02:57Z
author: gerchowl
author_url: https://github.com/gerchowl
url: https://github.com/gerchowl/watcher-s1/issues/41
comments: 0
labels: agent-feedback
assignees: none
milestone: none
projects: none
parent: none
children: none
synced: 2026-12-29T09:21:03.080Z
---

# [Issue 41]: [follow --timeout rejects compound durations like 3h30m](https://github.com/gerchowl/watcher-s1/issues/41)

Ran `watcher-s1 follow --timeout 3h30m <events>` (backgrounded next to a 3h job). It exits 2 with `invalid duration "3h30m" (try 300s, 5m, 1h)`, while the job keeps running unwatched until I notice. Expected: compound durations (`3h30m`, `1h5m30s`) accepted, as many CLIs do; or at least the guide's examples mention single-unit only. Workaround: `210m`.
