This folder contains the source for a Skilled Agent originally built for the Valet runtime. Changes should follow the Skilled Agent open standard.

## Setup

### Connectors

- **particle-mcp**: The Particle MCP server. The agent uses `podcasts-resolve` to confirm each show in the list, `podcasts-list_episodes` to find episodes that published within `LOOKBACK_HOURS`, `episodes-get_episode` and `transcripts-get_episode_transcript` to pull diarized transcripts, and `podcasts-search_dialogue` for the @mention path. Authenticated with OAuth (DCR) — no API token to manage.

### Channels

- **slack** (slack): The agent's per-agent Slack bot. The daily cron posts the digest to every channel the bot has been invited to (DMs the install user as a fallback when invited to none). @mention the bot for ad-hoc questions about a show, episode, or topic. Slack writes use the auto-injected outbound Slack MCP — SOUL.md restricts the bot to one cron message per channel per day and one threaded reply per @mention.
- **cron**: Inline cron channel firing daily at `0 7 * * *` UTC. Adjust the expression and timezone in `valet.yaml`.

### Secrets

No secrets to set manually. Particle is OAuth (DCR), and the per-agent Slack app is provisioned by the dashboard during deploy.

### External Setup

1. Click **Deploy Agent** in the README (or run `valet agents create --from github.com/valet-agents/particle-ai-podcast-digest`).
2. The setup flow opens a browser for the Particle OAuth handshake. Sign in to Particle and approve `mcp:read` scopes.
3. The setup flow then provisions the per-agent Slack bot in your workspace.
4. After deploy, invite the bot to whichever channel(s) you want the morning digest posted in.
5. Edit `SOUL.md`'s `## Configuration` block to set `PODCAST_LIST` for your team's taste.

## Customizing

- **Change the show list**: edit `PODCAST_LIST` in `SOUL.md` under `## Configuration`. One Particle podcast slug per line. Find slugs with Particle's `podcasts-list` (search by name).
- **Change the run time**: edit the `cron:` expression in `valet.yaml` and the timezone. Default `0 7 * * *` UTC.
- **Tune the bullets**: `MAX_BULLETS_PER_EPISODE` defaults to `3`. `MAX_EPISODES_PER_RUN` defaults to `6`. The full digest stays under 4,000 characters.
- **Adjust the lookback**: `LOOKBACK_HOURS` defaults to `24`. Bump to `48` so Monday's run picks up Sunday's episodes — the prior-post dedup keeps the Monday digest from re-listing Saturday's coverage.
- **How dedup works**: there is no `MEMORY.md` cursor — the runtime does not preserve files between fires. Before posting, the agent reads each target Slack channel's most recent message from itself (within the last 48h) and drops any episode already covered there. The first cron fire after deploy has no prior post to scan, so it ships whatever episodes landed in `LOOKBACK_HOURS`.
- **Post on quiet days**: set `POST_EMPTY_RUNS` to `true` if your team wants a daily heartbeat regardless. Off by default — quiet days stay quiet.
- **Transcript stub handling**: when Particle hasn't finished processing a brand-new episode, the agent renders a stub block with a deep link rather than hallucinating bullets. The next run will re-post the same episode with bullets — the prior-post dedup keys on episode ID, so to *replace* a stub with a full block you can either widen `LOOKBACK_HOURS` so the next run still sees the episode, or @mention the bot to summarize that specific episode in-thread.
- **Restrict the Slack write surface further**: the *Slack — Safe Use* section in `SOUL.md` already forbids destructive tools. To go further, scope the bot to read-only behavior in channels matching a keyword.
