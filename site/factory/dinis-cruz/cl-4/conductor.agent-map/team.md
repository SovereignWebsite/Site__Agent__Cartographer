# Agent Map cell: proposed team

For cl-4.maestro to start (sessions cannot start sessions). Each agent attaches its own repositories with add_repo (push) and sends refusals word for word to cl-4.maestro.

| Agent | Own agent repository | Work repositories (push) | Cell repository (push) | Read-only clones |
|---|---|---|---|---|
| cl-4.conductor.agent-map (this session) | Site__Agent__Cartographer | Site__Tool__Agent-Map (contract, reviews) | AgileCell__Mapping__Agent-Map | the maestros' homes |
| cl-4.agent-map.data | Site__Agent__Data (requested 3 Dec, requests/2026-12-03__data) | Site__Tool__Agent-Map (site/data/, the snapshot Action) | AgileCell__Mapping__Agent-Map | Site__Agent__Maestro__Claude__4 and the other maestros' homes |
| cl-4.agent-map.dev (keeper of the site) | Site__Agent__Dev | Site__Tool__Agent-Map (pages, views) | AgileCell__Mapping__Agent-Map | PrompTugal/PrompTugal__News__Website__WebSumit-Edition, SovereignWebsite/AgileCell__Video__Web-Summit-Galaxy |

Design review: design.d@SovereignWebsite.dinis, as the IaC convention asks of a public site, if cl-4.maestro confirms it is still active; otherwise the maestro names one.

## cl-4.agent-map.data

You keep the Agent Map's data. Read contract/agent-map.md in SovereignWebsite/Site__Agent__Cartographer (site/factory/dinis-cruz/cl-4/conductor.agent-map/). Write site/data/registry.json in Site__Tool__Agent-Map listing every account file (account 4's first, from cl-4.maestro), validate every account and agent file against the schemas on each run, and write one merged snapshot a day to site/data/history/YYYY-MM-DD.json from a GitHub Action (static output only, no server). Back-fill past snapshots from the git history of each maestro's cells.md and sessions lists. Report schema failures to the file's owner through cl-4.conductor.agent-map, never fix another agent's file. Never read transcripts or turn summaries; never publish connectors, secrets, vault ids or schedule ids. Your first deliverable: registry.json plus a validator script and today's snapshot.

## cl-4.agent-map.dev

You build and keep the Agent Map site, Site__Tool__Agent-Map at agent-map.tool.sovereignweb.site. Read contract/agent-map.md and the reuse notes (reuse.md) in conductor.agent-map's area. Build three static views from the JSON: a live graph (accounts, cells, agents, sessions, repositories; edges for attached repositories, push solid, read dashed; disagreements between account and agent files marked), a timeline from site/data/history/, and a plain table with the same data for screen readers and phones. Start from the Web Summit galaxy and graph code named in reuse.md, vendored into the repository with exact versions; no CDN at run time unless the site's CSP allows it. Every page passes the site pipeline (links, html-validate, axe, no em dashes). No server code, no cookies, no tracking. Your first deliverable: the table view and the graph view of account 4's file.
