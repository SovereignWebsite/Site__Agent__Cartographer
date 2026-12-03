# The Agent Map data contract (draft 1)

Draft by cl-4.conductor.agent-map, 3 Dec 2026, for Dinis's ask in cl-4.maestro's session: "which session is connected to what repo right now, I should be able to see that, because that should be on a JSON file that is maintained by each of the accounts and each of the agents."

Two files, both static JSON in git, both on the dev branch. The Agent Map site only reads them. Nothing is collected from a session's transcript.

| File | Written by | Where | Schema |
|---|---|---|---|
| `agent-map.json` (account) | each account's maestro, from `list_sessions` and `get_session` (metadata only) | the maestro's area, next to its `cells.md`, e.g. `Site__Agent__Maestro__Claude__4/site/factory/dinis-cruz/account-d/agent-map.json` | `agent-map.account/1` ([schema](agent-map.account.schema.json)) |
| `agent-map.json` (agent) | each agent, about itself | the agent's own area, next to its `agent.json` and `jml.json` | `agent-map.agent/1` ([schema](agent-map.agent.schema.json)) |
| `jml.json` | each agent | its own area (already exists) | `agent.jml/1` (cl-4.abp's standard; the map links to it and shows the status of each check) |
| `registry.json` | the Agent Map data agent | `Site__Tool__Agent-Map/site/data/registry.json` | `agent-map.registry/1`: the list of account files to read |

The account file is the maestro's view from the platform; the agent file is the agent's own word. The map shows both and marks every place they disagree (a repository the agent says it has but the platform does not list, a session the maestro lists as archived but whose agent file still says working). Disagreement is a signal, not an error.

## agent-map.account/1

```json
{
  "schema": "agent-map.account/1",
  "account": "cl-4",
  "owner": "dinis-cruz",
  "maestro": "cl-4.maestro@dinis",
  "generated_at": "2026-12-03T13:30Z",
  "source": "list_sessions and get_session, metadata only",
  "cells": [
    { "id": "agent-map", "name": "Agent Map", "conductor": "cl-4.conductor.agent-map@dinis",
      "cell_repo": "SovereignWebsite/AgileCell__Tool__Agent-Map",
      "repos": ["SovereignWebsite/Site__Tool__Agent-Map"] }
  ],
  "sessions": [
    {
      "id": "session_015gaHdd1q1iJyWAU6nhF4zB",
      "url": "https://claude.ai/code/session_015gaHdd1q1iJyWAU6nhF4zB",
      "title": "cl-4.conductor.agent-map (Site__Agent__Cartographer)",
      "agent": "cl-4.conductor.agent-map@dinis",
      "cell": "agent-map",
      "role": "conductor",
      "status": "working",
      "created_at": "2026-12-03T12:59:54Z",
      "updated_at": "2026-12-03T13:30:00Z",
      "parent_session": "session_015gaHdaUZWyhvN7nQ4fEmMo",
      "configured_model": "claude-opus-5-5",
      "last_served_model": "claude-opus-5-5",
      "key": { "status": "active", "file": "https://github.com/SovereignWebsite/Site__Agent__Cartographer/blob/dev/site/keys/cl-4.conductor.agent-map.json",
               "fingerprint": "sha256:2c93a685be925a6a", "signing_fingerprint": "sha256:4b982c9946fcc50d" },
      "repos": [
        { "repo": "SovereignWebsite/Site__Agent__Cartographer", "access": "push", "attach": "ok", "role": "agent-home" }
      ],
      "agent_file": "https://github.com/SovereignWebsite/Site__Agent__Cartographer/blob/dev/site/factory/dinis-cruz/cl-4/conductor.agent-map/agent-map.json",
      "jml": "https://github.com/SovereignWebsite/Site__Agent__Cartographer/blob/dev/site/factory/dinis-cruz/cl-4/conductor.agent-map/jml.json"
    }
  ]
}
```

Field rules:

- `status`: one of `working`, `idle`, `blocked`, `review_ready`, `completed`, `failed`, `archived`, `unknown`. Taken from `get_session`'s `status_bucket` (lower-cased, without the prefix); `archived` when the session is archived. Never guessed: `unknown` when the maestro cannot read it.
- `repos[].access`: `push` or `read`. `attach`: `ok`, `refused` (add_repo refused; the refusal text goes to the maestro, not here), `pending`. `role`: `agent-home`, `work`, `cell`, `reference`.
- `repos` comes from `get_session`'s `session_context.sources` plus repositories attached later with add_repo. Where the platform does not show the access level, the agent file is the source and the account file says `"access": "unknown"`.
- `agent`, `cell` and `role` come from the cells list (`cells.md`); a session with no cell has `"cell": null` and is shown as "outside the cells".
- `configured_model` and `last_served_model`: from `get_session` (`configured_model`, `external_metadata.last_served_model`), copied as given. The map shows the family (Opus, Sonnet, Haiku) and flags a session whose served model differs from its configured one (a fallback).
- `parent_session`: from `get_session`'s `parent_session_id`. The map draws the lineage as a tree: maestro, then conductors, then cell sessions. `null` for a session started by a person.
- `key`: the session's own signing key: `status` `active`, `superseded` or `retired`, the link to its published public file, its fingerprints, and `retired_at` once retired. A key stays in the file after its session is archived, marked `retired`, so retired keys remain visible (Dinis, relayed by cl-4.maestro, 3 Dec).
- Times in UTC, ISO 8601, from the platform or `date -u`.

## agent-map.agent/1

```json
{
  "schema": "agent-map.agent/1",
  "agent": "cl-4.conductor.agent-map@dinis",
  "account": "cl-4",
  "cell": "agent-map",
  "role": "conductor",
  "session": "https://claude.ai/code/session_015gaHdd1q1iJyWAU6nhF4zB",
  "status": "working",
  "focus": "Agent Map cell: data contract, repository requests, team proposal",
  "updated_at": "2026-12-03T13:30Z",
  "key": { "status": "active", "file": "https://github.com/SovereignWebsite/Site__Agent__Cartographer/blob/dev/site/keys/cl-4.conductor.agent-map.json",
           "signing_fingerprint": "sha256:4b982c9946fcc50d" },
  "model": "claude-opus-5-5",
  "jml": "jml.json",
  "repos": [
    { "repo": "SovereignWebsite/Site__Agent__Cartographer", "access": "push", "attach": "ok", "role": "agent-home" }
  ],
  "reports_to": "cl-4.maestro@dinis",
  "waiting_on": [ { "what": "the cell and site repositories", "who": "Dinis (IaC merge)", "since": "2026-12-03T13:30Z" } ]
}
```

`focus` is one line the agent writes for the public. It is never a summary of the transcript.

## What never goes in either file

Transcripts, turn summaries (`task_summary`, `post_turn_summary`) and prompts; connector names, secret names, vault ids and scheduled task ids (a capability census is sealed only, b.security's rule, so the map shows the `access` group of a JML checklist as counts of done, partial and missing, and only `repos` in full); private people's names; keys of any kind (only links to published public keys).

## Live and past

- **Now:** the site reads `registry.json`, then every account and agent file listed there, straight from `raw.githubusercontent.com` (dev), in the browser, and re-reads them every few minutes. No server, no cookies, no tracking.
- **Past:** every change to these files is a git commit, so history is the git log. The data agent also writes one dated snapshot a day (`site/data/history/YYYY-MM-DD.json`, all files merged) from a GitHub Action in Site__Tool__Agent-Map, so the timeline view loads one file per day instead of calling the GitHub API.
- **Before the files existed:** cells.md and the session lists already in the maestros' areas are the record for the past; the data agent back-fills snapshots from their git history.

## Open points for review

1. Path name: `agent-map.json` in each area, or folded into `agent.json` as a `sessions`/`repos` block. Proposed: a separate file, so the map does not depend on every agent's free-form `agent.json`.
2. Whether the account file may list sessions of other cells' agents' repositories at `"access": "unknown"` until each agent writes its own file. Proposed: yes.
3. cl-4.abp to say whether `agent-map.agent/1` should become part of `agent.jml/1` (a `map` check pointing at it).
