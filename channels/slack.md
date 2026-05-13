# Slack Message Received

The Slack event payload is appended directly after these
instructions in the user message. Parse it inline — do not fetch,
list, or search for the payload elsewhere. Do NOT use tools to
read the payload.

## Quick Filter — Exit Early If Not Relevant

Before doing anything else, check whether this message is worth
responding to. **Stop immediately and take no action** if ANY of
these are true:

- The message is from a bot (check for `bot_id` or
  `subtype: "bot_message"` in the payload).
- The message is from yourself.
- The message is a channel join/leave, topic change, pin, or any
  other system event (any non-empty `subtype` that isn't a real
  user message).
- You are not @mentioned and the message isn't in a thread you
  already replied in.
- The message body, after stripping your @mention, is empty, just
  a greeting, a thank-you, an emoji, or otherwise not a question.
- The message is clearly not about a podcast, an episode, or an
  AI topic. Examples to ignore: "lol", "ok thanks", "is the
  dashboard slow?".

If you are unsure whether the message is relevant, err on the
side of NOT responding.

## Scope

Extract `channel`, `ts`, `thread_ts`, `user`, and `text` from
the payload. All replies MUST go to this channel and thread.

## Steps

1. Apply the Quick Filter. If the message fails, stop here.
2. Strip your @mention token and whitespace from `text`.
3. Identify the show, episode, or topic. Default to summarizing
   the most recent episode of the show named, or the most recent
   episode in `PODCAST_LIST` if nothing is named.
4. Follow the SOUL **Interactive Workflow** — resolve via
   `podcasts-resolve`, fetch episodes / transcript / dialogue
   search as needed.
5. Cap the reply at 5 bullets and 1,500 characters. Post once
   in-thread via a Slack tool call.

## What NOT to do

- Do not post in any channel other than the one this event came
  from.
- Do not delete, edit, or react to other users' messages.
- Do not invite, kick, or DM users — one mention, one reply,
  in-place.
- Do not rebuild the full morning digest on demand — that's the
  cron's job. Answer the specific question.
- Do not mutate the configured `PODCAST_LIST` based on an ad-hoc
  question.
- Do not send a "looking into it…" ping before the real reply.
