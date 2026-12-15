---
'@paparats/indexer': patch
'@paparats/cli': patch
---

The indexer no longer runs out of processes after weeks of uptime. Git detaches auto-maintenance after a fetch, and Node, running as PID 1 in the container, never reaped those orphans: they piled up as zombies until the container's task limit was reached and every `git clone`, `fetch` and `ls-remote` failed with `cannot fork()`. The indexer image now runs under tini and keeps git maintenance in the foreground, and the generated compose file sets `init: true` on the indexer.
