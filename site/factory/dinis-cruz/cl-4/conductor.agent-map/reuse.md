# What the Agent Map can reuse from the Web Summit work

Read 3 Dec 2026 by plain git clone (dev branches) of PrompTugal/PrompTugal__News__Website__WebSumit-Edition (Apache-2.0) and SovereignWebsite/AgileCell__Video__Web-Summit-Galaxy. Nothing was run.

## The finding first

Neither repository holds WebGL. The Galaxy cell keeps only the film's record (production.json speaks of "a new 49-second WebGL scene: six suns, 117 planets"); the renderer is in Site__Agent__Studio (studio.agents.sovereignweb.site/productions/web-summit-galaxy/) and the original Galaxy at web-summit.sgit.ai/people/dinis/app/. The WebSumit-Edition views are Canvas 2D, SVG and Cytoscape. To reuse the WebGL galaxy, Site__Agent__Studio is the next repository to read.

## Take as is

1. **Cytoscape.js 3.30.2**, vendored with its MIT licence: `assets/vendor/cytoscape/`. Static, no CDN.
2. **Build-time layout and ranking**: `newsroom/build/features/graph/layout.mjs` (Fruchterman-Reingold, Barnes-Hut, seeded) and `rank.mjs` (degree, betweenness, PageRank). Pure functions; large graphs draw at once.
3. **History timeline**: `newsroom/build/features/newsroom-draw.mjs` `swimlanes()` and `heatgrid()`: static SVG, one lane per agent with marks. Sessions become lanes; attach and commit events become marks.
4. **The graph data pattern** of `api/v1/graph/explorer.json` (`data/schemas/graph.schema.json`): typed nodes, index-packed edges, verbs with inverses. Here: types account, cell, agent, session, repository; verbs `attached-push`, `attached-read`, `member-of`, `runs-as`.

## Adapt

5. **The live agent map**: `assets/newsroom/live.js` with its builder `agents-live.mjs`. Hubs with agents around them, pulses along edges at their real times, an hourly scrubber, polling a static JSON built from git trailers (`Agent:`). The closest thing to "in real time or in the past": swap people for accounts and exchanges for attach events.
6. **The graph explorer**: `assets/graph/engine.js` and `explorer.js` (N-degree walk, paths, state in the URL). Heavy and newsroom-specific; strip commands and captions.
7. **Seed data and fetch pattern**: `newsroom/tools/sync-agents.mjs` (reads each account's agent.json from raw.githubusercontent, no token), `assets/newsroom/agents-snapshot.json`, `board/abp/repo-map.json` (declared access only, 81 agents).
8. **`assets/graph/gravity.js`**: bodies orbiting wells on canvas, if a galaxy look is wanted without WebGL.
9. The Galaxy cell's `.github/ci/build.mjs` writes `changes.json` from git log: a ready history feed. Its colour tokens match this site's.

## Leave

The film record itself; the world, industry, riskmandate, past, cloud and aggregator views; the encrypted observability view.
