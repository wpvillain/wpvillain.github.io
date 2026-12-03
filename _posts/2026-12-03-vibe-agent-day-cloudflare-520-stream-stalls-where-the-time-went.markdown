---
layout: post
title: "A Day of Vibe Agent Work Timed From the Logs: 5 Stream Stalls, Cloudflare 520s and Where the Other 90% Went"
seo_title: "Mistral Vibe stream stalls, Cloudflare 520/504 and api_timeout: a day timed"
description: "I blamed three '502s' for a slow day of building a WooCommerce block-theme demo with Vibe agents. The logs said otherwise: Cloudflare 520/504 were cheap, five 720-second stream stalls cost an hour, and the rest was sentinel runs in series, late visual parity checks and block serialization surprises. Numbers, causes and the seven issues I opened."
date: 2026-12-03 09:00:00 +0700
categories: vibe ai devops
tags: [vibe, mistral, windfinder, ai, ai-agents, cloudflare, timeout, api-timeout, performance, block-themes, woocommerce, workflow]
case_category: ai
case_status: documented
---

Yesterday I built a demo shop theme (an HTML prototype, then a block-theme fork, then a WooCommerce layer and a review gate) with [Windfinder](https://github.com/imagewize/windfinder) agents running in Mistral Vibe. It took about 11.6 hours of session time. It felt slow, and Vibe had thrown "502" errors three times. So I did what I should do more often: I read the logs and timed it.

## What the "502s" actually were

They were not 502s. From `~/.vibe/logs/vibe.log` for the day:

- **Cloudflare 520 and 504** from the model API, at least 7 distinct retry events (4 logged 520s with a 30 s retry delay, 3 logged 504s with a delay of about 1 s).
- **5 `StreamStalledError` events**: "The model produced no output within 720 seconds".
- **A handful of `ReadError` and `ConnectError` retries**, including a DNS failure (`nodename nor servname provided`) that was my own network dropping.
- **14 `smart_approve` classifier timeouts** (10 s each), harmless.

The retry log line is written when the retry fires, so a stall logged at 04:38 UTC began 12 minutes earlier.

## The cost, by type

| Event | Count | Cost |
|---|---|---|
| Stream stall (720 s) | 5 | 60 min |
| Cloudflare 520 (30 s retry delay) | 4 logged | ~2 min |
| Cloudflare 504 (~1 s retry delay) | 3 logged | small, plus the unlogged wait before each 504 |
| Classifier timeouts (10 s) | 14 | ~2.3 min |
| ReadError / ConnectError | 9 | seconds each |

Measurable total: roughly 65 to 70 minutes, about 10% of the day. The Cloudflare errors that looked so dramatic cost almost nothing, because the client retries them quickly. The stalls cost the hour, and four of the five landed within 90 minutes of each other in the afternoon.

## The 720 seconds is my own setting

`StreamStalledError` after 720 s matches `api_timeout = 720.0` in my `~/.vibe/config.toml`. I had raised it so long generations would not be cut off. The price: when a stream silently dies, Vibe waits the full 12 minutes before it retries. Lowering it to roughly 120 to 180 s would make a stall cost 2 to 3 minutes. The risk is cutting off a legitimately slow long generation, so it is a trade-off to pick on purpose, not a default to copy. (I have not changed mine yet; the docs issue is below.)

## Where the other 90% went

The logs have no per-step timings, so this comes from git commit gaps and session times. It includes any time I was away from the keyboard.

- **Sentinel runs in series.** Eleven runs that day (one sentinel log file per run), 40 to 120 s each, usually after each individual fix. Backgrounding them only started after I asked "what is taking all this time?".
- **Visual parity found late.** The content width, an unstyled footer form and two sections that should have been columns surfaced only after the theme was live and the checks had passed. Each cost an edit, a check run and a screenshot.
- **A review that missed the obvious.** The review subagent did not flag the footer form using browser defaults. A later subagent run failed with `Response validation failed ... body.data.id Field required`, so the review had to be repeated.
- **Block serialization surprises.** Things that look right in the editor fail the sentinel's save check on WP 7.x:
  - the deprecated `fontSize` attribute form (use `style.typography.fontSize: "var:preset|font-size|x-small"`),
  - `clamp()` spacing values written with spaces,
  - navigation blocks without an explicit label picking up a junk `aria-label=" 2"`.
- **Small tool slips.** A double-escaped quote, `sed` choking on the `|` in `var:preset|...`, a wrong tool call signature and a mistyped background process ID. Each is a retry.
- **Approval round trips** on every `wp` and site write.

## What I changed

Each of these became a Windfinder issue with the problem, a proposal and acceptance criteria:

1. [#137](https://github.com/imagewize/windfinder/issues/137): document the block serialization gotchas.
2. [#131](https://github.com/imagewize/windfinder/issues/131): a prototype-versus-live parity gate (measure at 1440 and 390) before the first sentinel run.
3. [#132](https://github.com/imagewize/windfinder/issues/132): the `wp-reviewer` fork review step must check form controls against the prototype, and the subagent validation failure needs a root cause (retitled after review — there is no separate `fork-reviewer` profile).
4. [#133](https://github.com/imagewize/windfinder/issues/133): collect all findings, fix them in one pass, run one background sentinel.
5. [#134](https://github.com/imagewize/windfinder/issues/134): document stall and timeout behaviour, including `api_timeout`.
6. [#135](https://github.com/imagewize/windfinder/issues/135): a tool-hygiene note (edit tool for pipes and quotes, copy process IDs).
7. [#136](https://github.com/imagewize/windfinder/issues/136): an allowlist for the demo flow's `wp` and sentinel commands.

Update after a pass over the open issue list: #134's body now carries the exact per-timestamp log breakdown above, #132 was retitled as noted, and two more issues came out of the same review — [#138](https://github.com/imagewize/windfinder/issues/138) (the "playbook" several issues point at does not exist in the repo yet) and [#139](https://github.com/imagewize/windfinder/issues/139) (the generated `PROMPTS.md` outcome/commit columns go stale after each stage). Together with the pre-existing #128 and #129, that makes 11 open issues.

## How to do this yourself

Reading the log takes a minute:

```bash
grep -E "Retrying model completion|StreamStalledError|Status 5" ~/.vibe/logs/vibe.log | tail -50
```

Count by type, remember that the timestamp is when the retry fired, and compare against your `api_timeout`. If the biggest bucket is a timeout you set yourself, that is the cheapest fix of the day.

## The lesson

The error that annoys you most is not always the one that costs the most. Three loud Cloudflare errors cost me minutes. One quiet setting cost me an hour. Another 90% of the time was process: checks run one at a time, found-late differences and rules the agent only learned from failures. Those are fixable in the skills, which is where the issues above go.
