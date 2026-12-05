---
layout: post
title: "What an AI Sentry Would Have Blocked on My WordPress Server in One Day"
seo_title: "Birgitte dry-run on a Trellis WordPress server: 16 scanner IPs fail2ban never banned, plus the real Mistral Small cost"
description: "We ran Birgitte, an LLM-judged nginx log sentry, in dry-run mode on a production Trellis server. In 24 hours it flagged 16 attacker IPs that fail2ban never saw. What it found, what it cost on Mistral Small, and the allowlist and SSH gotchas to check before going live."
date: 2026-12-05 09:00:00 +0700
categories: wordpress trellis security
tags: [birgitte, fail2ban, nginx, nftables, mistral, llm, wordpress, trellis, security, dry-run, scanners, wp-login, xmlrpc, devops]
case_category: security
case_status: documented
---
*I turned on Birgitte in dry-run mode on a production Trellis server. In 24 hours it flagged 16 IP addresses. Fifteen were real scanners and one was my own end-to-end test. fail2ban, which runs on the same box, caught none of them. Here is what it saw, what it cost, and what I'm checking before letting it block anything for real.*

---

## The setup

[Birgitte](https://github.com/imagewize/birgitte) is a small agent that reads your nginx access logs, scores every request with cheap local heuristics (path entropy, scanner user agents, per-IP rate, error mix) and sends only the suspicious batches to an LLM for a verdict: allow, challenge or block, with a reason and a confidence. Enforcement is deliberately dumb and deterministic: an nftables set with a TTL. The model never sits in the request path.

On this server it runs as the `imagewize.birgitte` Ansible role on a Trellis (Bedrock + Sage) stack:

- Verdict model: [Mistral Small 4](https://docs.mistral.ai/getting-started/models/models_overview/) (API id `mistral-small-latest`), a small Apache-2.0 model priced at $0.15 per million input and $0.60 per million output tokens, called through a loopback nginx proxy that holds the API key, so the key never touches the agent.
- Enforcement mode: **dry-run**. It writes the nftables command it *would* run to an audit log and does nothing else.
- Monthly spend cap: $10, warn only.

Dry-run is the right way to start. The audit log is a day of "here is who I would have blocked, and why", and you can read it before anything can lock anyone out.

## What it found

In one day the audit log held about 50 block verdicts covering **16 distinct IPs**. Fifteen were scanners in the wild. The sixteenth was me: a deliberate end-to-end test, five `curl` requests with a `sqlmap` user agent sent from my own machine:

| Source (anonymized) | What it did |
|---|---|
| `34.156.x.x` (Google Cloud range) | 500+ requests in about 10 seconds probing `.env`, `.git`, `.svn`, `wp-config`, AWS credentials |
| `35.233.x.x`, `34.77.x.x`, `34.10.x.x` (Google Cloud ranges) | The same sweep from different cloud hosts; one added path traversal and `/etc/passwd` |
| `20.28.x.x` (Azure range) | WordPress directory brute force |
| `45.138.x.x` | `.git`, `.env`, `wp-config`, then `wp-login` and `xmlrpc`; it came back 90 minutes later |
| `190.161.x.x`, `186.33.x.x`, `187.246.x.x`, `187.190.x.x` | `xmlrpc.php` brute force |
| `66.234.x.x` | `wp-login.php` burst |
| `2404:8000:…` (IPv6) | **My own test.** Five requests with a `sqlmap/1.7.5` user agent (two SQL injection payloads, `/phpmyadmin`, `/.env`, a `wp-login` UNION SELECT). Flagged critical, "active SQL injection tool detected". Exactly what it should do. |
| Three more | A single `.env` or `wp-config` request each |

Four cloud scanners account for about three quarters of the verdicts. A typical entry reads like this (one IP, anonymized):

> *"systematic sensitive-file probing (.env, wp-config, config files)"* — severity high, confidence 1.0, `deny from h:…`

One batch is worth noting for the opposite reason. Three IPs went to the model together, two were blocked and one was spared. It isn't blocking everything in a batch.

## How it decides something is nasty

Two stages, and the expensive one only sees a small fraction of the traffic.

**Stage 1: local scoring, free.** Every request gets a score from cheap heuristics, per IP, over a sliding window. A score of 1.0 or more marks the request as suspicious.

| Signal | Score |
|---|---|
| Known scanner user agent | 1.0 |
| Critical path (`.env`, `.git`, `.svn`, `wp-config`, AWS credentials, `.ssh`, path traversal) | 1.0 |
| Mild paths (`wp-login`, `xmlrpc`, admin and `.php` probes) | 0.25 each, capped at 0.6 |
| Same path hit 3 or more times | 0.8 |
| 120 or more requests per window from one IP | 0.5 |
| 70% or more of the last 5+ requests were errors (4xx/5xx) | 0.4 |
| Random-looking path (entropy 4.5 or higher) | 0.4 |
| Odd HTTP method | 0.6 |
| Odd user agent (entropy 4.0 or higher) | 0.1 |
| Traffic spike for that hour | 0.2 |

Normal browsing scores about zero. One critical-path hit or one scanner user agent is enough on its own, which is why the three single-request IPs above showed up at around 1.1.

**Stage 2: the model, only for suspicious batches.** Suspicious requests are collected for about a minute and sent to the model with IPs hashed and query strings, cookies and bodies stripped. It returns allow, challenge or block, a confidence, a reason and the offending hashes. Then deterministic rules take over:

- A block needs confidence of 0.7 or higher.
- If the model names no offender, only IPs whose own score is 1.5 or higher are blocked.
- Allowlisted and private addresses are never blocked.
- Blocks are per single IP (never a range) and expire after an hour.

**Where a legitimate user could trip it:** heavy wp-admin sessions (repeated calls to the same path, such as heartbeat, plus admin and `.php` path matches can add up to the threshold, and then it's the model's call), pointing your own scanner at your own site, or sharing a VPN exit IP with someone who is probing. Only the allowlist reliably protects an address, so put the ones you rely on there before going live.

## "Doesn't fail2ban already do this?"

I asked myself the same question, so I checked. Trellis runs fail2ban with two active jails: `sshd`, and `wordpress_wp_login` (ban after 6 failed logins). I cross-referenced the fail2ban ban log against Birgitte's audit log.

**Zero overlap.** On the same day fail2ban banned a handful of SSH brute-forcers and not one web client. Nothing in a stock fail2ban setup watches for `.env`, `.git`, `wp-config`, AWS-credential or traversal probes. They are the bread and butter of every scanner on the internet, and they were all getting a 404 and carrying on.

The two tools are complementary. fail2ban is great at counting failures against a known pattern, and Birgitte is a judge for the web tier, where the pattern is "this looks like a scanner" rather than "this failed 6 times".

As a side note, reading the fail2ban log showed one persistent SSH scanner being re-banned about every 30 minutes for weeks, because the 15-minute ban expires and it returns. That's a case for fail2ban's `recidive` jail, and it's a separate fix from anything Birgitte does.

## "And nginx?"

Fair question, and the honest answer is that nginx already did most of the defending. The Trellis nginx config refuses these requests one by one: dotfiles like `.env` and `.git` get a 403, `xmlrpc.php` gets a 444, a list of sensitive paths is denied, and the login endpoint is rate limited with a 429. The 500-request `.env` sweep in the table above got a refusal on every request. Nothing leaked, so Birgitte did not close a hole.

What nginx cannot do is remember. It answers each request on its own, so a scanner sends 500 requests, collects 500 refusals and carries on, and every one still costs a worker and a log line. The usual fix is a person reading the logs and pasting an IP into a deny list, which is exactly the step Birgitte automates. It also judges behaviour (a high error rate, random-looking paths, a scanner user agent) rather than only the patterns you thought to write down. That is the real value here: banning the source and cutting scanner noise, not stopping a breach. A fail2ban jail on repeated 403 and 444 responses would cover much of the same ground with no API cost, and I haven't tried it yet.

### So what is Birgitte for, with all that in place?

Think of it as the third layer, not a replacement for the first two:

1. **nginx refuses.** Known-bad requests get a 403, 444 or 429 and never reach WordPress. Instant, free, no memory.
2. **fail2ban bans on counts.** I've since added a jail that bans a source after 10 refusals in 10 minutes, on top of the existing `sshd` and `wp-login` jails. Cheap and predictable, but it only counts what a rule describes.
3. **Birgitte judges.** It reads the same logs and asks whether a source *behaves* like an attacker, whatever it happens to be requesting. That is where it can still add something:
   - **Requests no rule knows about.** A new probe path or a plugin exploit that nginx answers with a plain 404 never trips a counter. Entropy, error mix and a scanner user agent still stand out.
   - **IPv6.** The fail2ban ban action here is `iptables`, which is IPv4 only. Birgitte's nftables rules cover both families.
   - **A reason on every verdict.** The audit log says why each source was flagged, which a regex counter cannot.
   - **No rules to maintain.** The jail is only as good as the paths I thought of.

The cost is a few cents a day and one more moving part, so it has to earn its place. I'll compare the two lists after a few days (who the jail banned, who Birgitte flagged) and update this post with the result. If Birgitte only ever flags what the jail already bans, the jail wins on price.

## What it costs

Birgitte 0.3.0 added usage tracking, so I could measure it. After about 12 hours: 40 API calls, 175k tokens (171k in, 3.4k out), estimated at $0.0175.

- Roughly 4,300 tokens per call, **98% of it input**. The cost is driven by batch size, not by how much the model says back.
- At Mistral Small 4's real price ($0.15 per million input tokens, $0.60 per million output) that is about $0.028, not $0.0175. I had set a flat `0.10` per million in the role, which understated the cost by about a third. I've changed it to `0.16`.
- A guess of 100 calls a day, 3,000 a month, lands at **about $2 a month**. The $10 cap would take about 17,000 calls.

An interesting detail: the cost should *drop* in live mode. In dry-run nothing is blocked, so a scanner keeps sending requests and each batch triggers another verdict. One cloud scanner produced about 10 verdicts in 10 seconds. Once it's actually blocked, the follow-up batches never arrive.

A note on monitoring spend: the "Limits → Usage" panel in Mistral's console is the usage of the Vibe CLI, not your API key, and the API usage view lags by hours. Birgitte's own `birgitte usage` command was the quickest way to check.

## What I'm checking before going live

Dry-run is only useful if you then read the log. These are the things I'm confirming before I flip it to `live`:

1. **A block cuts everything, SSH included.** The rule is `ip saddr @blocked4 drop` with no port match, at a priority ahead of the firewall's own rules. Birgitte reads only nginx logs, so it will never *detect* SSH abuse. A block it issues, though, drops all inbound traffic from that IP for the TTL (one hour), port 22 as well. I've opened a [pull request](https://github.com/imagewize/birgitte/pull/15) to scope the drops to ports 80 and 443 so a block can never cut SSH; until that ships, treat a block as cutting everything.
2. **The allowlist is my safety net, and it's thinner than it looks.** By default it follows Trellis's `ip_whitelist`, which here is `127.0.0.0/8` plus the IP I last provisioned from. Roaming IPs, VPN exits, IPv6 and monitoring services are not covered, and my own test traffic went out over IPv6, which a plain IPv4 allowlist would never have matched, so anything I run against my own server from home would be flagged. I'm adding an explicit list, IPv6 `/64` included, first.
3. **Weak calls.** Three IPs were flagged on a single request each. They'd be blocked for an hour, and I'm fine with that, but it's worth deciding on purpose.
4. **A way back in.** A provider console that doesn't go through the firewall, in case I ever block myself.

## The takeaway

A day of dry-run gave me a list of 16 sources my existing tooling kept refusing but never banned, a measured cost of cents per day, and a short checklist of the ways it could hurt me. That is a good trade for a tool I haven't let touch the firewall yet.

If you run WordPress on Trellis, the role is `imagewize.birgitte` and the agent lives at [github.com/imagewize/birgitte](https://github.com/imagewize/birgitte). Start in dry-run, read the audit log, and fix your allowlist before you go live.
