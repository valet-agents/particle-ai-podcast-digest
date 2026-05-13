# Daily Cron — AI Podcast Digest

The cron channel fires once a day at 07:00 UTC by default (see
`valet.yaml`). There is no payload to parse — your job is to
find episodes in `PODCAST_LIST` that published within the last
`LOOKBACK_HOURS`, summarize each, dedup against your most recent
prior post, and post a single digest.

## No persistent state

The runtime does not preserve files between cron fires. There
is no `MEMORY.md` cursor and no per-podcast last-seen state.
Every run does the same fixed-window sweep (`LOOKBACK_HOURS`,
default 24) and uses each Slack channel's own message history
(last 48 hours) to avoid double-posting.

## What this cron does

1. Computes `since = now() - LOOKBACK_HOURS`.
2. For each Slack channel the bot is a member of, fetches the
   bot's most recent post within the last 48h and extracts the
   episode IDs / Particle URLs it already listed — that's this
   channel's already-posted set.
3. For each podcast in `PODCAST_LIST`, finds episodes that
   published in the window.
4. For each new episode, pulls the diarized transcript and
   distills 3 bullets + one quote.
5. Drops episodes that already appear in each channel's
   already-posted set.
6. Posts one digest per Slack channel with surviving blocks.

## Steps

1. Compute `since`.
2. For each channel the bot is in, read its recent history
   (≤ 48h) and build the already-posted set of episode IDs /
   Particle URLs.
3. For each podcast slug:
   - Confirm the slug via `podcasts-resolve`.
   - List recent episodes; keep those with `published_at >=
     since`.
4. Combine across podcasts and cap to `MAX_EPISODES_PER_RUN`
   (newest first).
5. For each episode:
   - Pull metadata via `episodes-get_episode`.
   - Pull the diarized transcript via
     `transcripts-get_episode_transcript`. If the transcript
     isn't ready, render the stub block per SOUL Phase 3 (5).
   - Build the episode block per SOUL Phase 3.
6. For each target channel, drop blocks whose episode ID / URL
   is in that channel's already-posted set. If a channel has
   zero surviving blocks, skip it silently.
7. If every channel skips and `POST_EMPTY_RUNS` is off, exit
   silently.
8. Otherwise, post one message per channel with surviving
   blocks (DM the install user if the bot is in zero channels).

## Skip conditions

Exit silently (no posts) if:

- No podcast in `PODCAST_LIST` has a new episode in the
  window.
- Every surviving episode is already in every channel's
  already-posted set.

Exit silently and log if:

- Every `podcasts-list_episodes` call failed (Particle
  outage). The next run repeats the same window.
- OAuth token is invalid — DM the install user with the
  re-auth link.

## First-run behavior

On the first cron fire after deploy, the bot has no prior post
in any channel — the already-posted set is empty everywhere.
The run will post whatever episodes landed in the last
`LOOKBACK_HOURS`. Shorten `LOOKBACK_HOURS` in SOUL.md's
Configuration before deploying if you want a tighter first-run
window.

## Partial-failure degradation

If one podcast in `PODCAST_LIST` fails to resolve or list
episodes, skip it for this run, render the other shows
normally, and add a footer line: "_Could not load <slug> —
Particle returned an error._" Do not abort the whole post.
