---
layout: post
title: "WordPress 7.2 on Both Trellis Sites the Day It Shipped"
seo_title: "Same-day WordPress 7.2 update on Trellis/Bedrock: composer cooldown bypass, lockstep core packages, background deploys"
description: "I rolled WordPress 7.2 out to imagewize.com and demo.imagewize.com the day it was published. Two Bedrock gotchas bit: the composer cooldown policy withheld the release, and updating roots/wordpress alone silently did nothing because roots/wordpress-no-content moves in lockstep. The full round: local test, DB backups, parallel trellis deploys, production verification."
date: 2026-12-09 14:05:00 +0700
categories: wordpress trellis devops
tags: [wordpress, bedrock, trellis, composer, deploy, wp-ops, devops, updates, security]
---

*WordPress 7.2 landed at 15:33 UTC and by 07:58 UTC the next morning both of my Bedrock sites were running it in production. Most of that gap was me sleeping. The actual round took about an hour, and the interesting parts were not the update itself but the two places where Bedrock and my own tooling tried to stop me.*

---

## The setup

Both sites — `imagewize.com` (Bedrock + the Nynaeve Sage theme) and `demo.imagewize.com` (Bedrock + Elayne block theme) — live in one Trellis repo as `site/` and `demo/` subtrees, deployed to the same production box. Core is Composer-managed as `roots/wordpress`, pinned at `^7.0`, locked at 7.1.5.

Every Bedrock app in the repo has a composer cooldown policy: packages published less than a day ago are invisible to `composer update`, unless you bypass it per command. The idea is to never ride a broken release in the first hours. It has one exception list, and that list turned out to matter (more on that below).

## Gotcha 1: the cooldown withheld 7.2

WordPress 7.2 was published `2026-12-08T15:33:11+00:00`. When I ran the update it was eight hours old, so the cooldown quietly swallowed it:

```text
1 package version(s) withheld by the cooldown policy:
  - roots/wordpress (7.2) published 2026-12-08T15:33:11+00:00, available in 8 hours
Updating dependencies
Nothing to modify in lock file
```

The output is easy to misread: "Nothing to modify" looks like *you're already up to date*, when really the resolver never saw 7.2. Always read that line together with the withheld notice above it.

The policy is there for a reason, so I didn't touch `composer.json`. Composer has a documented per-command escape hatch:

```bash
composer update roots/wordpress --no-cooldown
```

That bypasses the cooldown for this one invocation, and tomorrow the package is available to everyone again. A security-relevant core release that ships outside the exception list is exactly what that flag is for.

Worth noting: my repo docs claim `roots/*` sits in the cooldown ignore list. The actual `composer.json` says otherwise — only `imagewize/*` and ACF Pro are ignored. Docs and policy had drifted apart; the flag worked regardless, but the exception list and the docs need to agree before the next core release.

## Gotcha 2: core is two packages, and they move in lockstep

With the cooldown out of the way, the update still did nothing. Resolution completed, lock file untouched, no error, no warning. `composer why-not` explained:

```text
roots/wordpress 7.2      requires    roots/wordpress-no-content (self.version)
roots/bedrock  dev-main  does not require roots/wordpress-no-content
  (but 7.1.5 is installed)
```

`roots/wordpress` — the core download — has a companion package, `roots/wordpress-no-content`, and version 7.2 requires the 7.2 companion (`self.version`). A partial update pins the companion at its locked 7.1.5, so the solver keeps core on 7.1.5 and reports nothing wrong.

The fix is to name both:

```bash
composer update roots/wordpress roots/wordpress-no-content --no-cooldown
```

```text
Lock file operations: 0 installs, 2 updates, 0 removals
  - Upgrading roots/wordpress (7.1.5 => 7.2)
  - Upgrading roots/wordpress-no-content (7.1.5 => 7.2)
```

This is my favorite kind of failure: silent success-shaped output with a fully deterministic cause. If you update Bedrock core and the lock file doesn't move, check for the companion package before assuming anything.

## The round itself

The round wasn't improvised off a mental checklist. It ran against a written procedure I keep as an agent skill — [wp-update-round](https://github.com/imagewize/windfinder/tree/main/skills/wp-update-round) — which lives in [windfinder](https://github.com/imagewize/windfinder), the GitHub repo every one of my projects loads its skills from. Whatever site I'm touching, the update round is the same file: preflight `composer outdated` and `composer audit`, a decision gate between the full screenshot-diff path and the fast path, DB backups before anything touches production, the deploy run in the background, and verification against production rather than against the deploy log.

For this round the skill's fast path applied — exactly one semver-safe package per site on a stack with atomic code rollback — so the before/after screenshot comparison wasn't warranted. The gates that stayed mandatory were the backups and the production verification, and both earned their place below. (That fast-path reading turned out to be too generous for a core release; the last section covers what changed in the skill because of it.)

With core installed locally, the steps per site:

**Local verification first.** The Trellis development VM (Lima) file-syncs `site/` and `demo/`, so the new vendor tree is live the moment composer finishes. Both sites passed:

```bash
# pages still serve
curl -s -o /dev/null -w "%{http_code}\n" http://imagewize.test/     # 200
curl -s -o /dev/null -w "%{http_code}\n" http://demo.imagewize.test/ # 200

# and actually run 7.2, not just have it on disk
trellis vm shell --workdir /srv/www/imagewize.com/current -- \
  wp core version --path=web/wp   # 7.2
```

Checking `wp core version` matters: a stale opcache or a half-synced vendor tree serves 200s on old code.

**DB backups before deploy.** Trellis code rolls back atomically with `trellis rollback`, but the database does not roll back at all. Core releases can run upgrade routines, so both production databases got pulled to my machine first:

```bash
wp-ops db-backup imagewize.com production
# imagewize_com_production_2026_12_09_13_55_30.sql.gz (11M)

wp-ops db-backup demo.imagewize.com production
# demo_imagewize_com_production_2026_12_09_13_55_51.sql.gz (10M)
```

The demo deploy's "Update WP database" task came back `changed`, which means 7.2 did run a migration on that install — the backup went from nice-to-have to the actual rollback plan.

**Commit, push, deploy.** Two commits (one per app — `site/composer.lock` and `demo/composer.lock` are separate release surfaces), pushed, then both deploys launched in parallel in the background. A Trellis deploy's on-server `composer install` takes ten-plus minutes, so never block a terminal on it:

```bash
cd trellis
trellis deploy production imagewize.com &
trellis deploy production demo.imagewize.com &
```

Both finished clean:

```text
main@bd461f3 deployed as release 20261209075816   # imagewize.com
main@bd461f3 deployed as release 20261209075821   # demo.imagewize.com
```

Those release timestamps are the rollback handles: `trellis rollback production <site>` steps back through them in seconds.

**Verify against production, not against hope.** The deploy output already said `failed=0`; the check that counts is what the server actually serves:

```bash
ssh web@imagewize.com 'cd /srv/www/imagewize.com/current \
  && wp core version --path=web/wp'   # 7.2
```

`wp core version` returned 7.2 on both installs, the `db_version` option read `64486` on both (same schema version — one didn't lag the migration), and both homepages returned 200 over HTTPS. Trellis flushes the cache and reloads php-fpm as part of the deploy, so there was nothing left to purge by hand.

## The check the fast path skipped

After the round closed, a fair question came up: two `200`s and matching version strings prove the sites are *up* — they say nothing about whether the *layout* survived. The skill has screenshot machinery for exactly that (`wp-ops update-snapshot` / `update-compare`), and its fast path is what let me skip it.

A true before/after diff was gone the moment production updated — the 7.1.5 baseline no longer exists anywhere. But the skill's step 9 still works after the fact, because it asks a different question: *is live the same as the environment I tested in?* Both sides run the same commit, same 7.2, same theme, same plugins. So I ran the snapshot pair the skill prescribes — production and the local VM, the manifest's six pages, desktop and mobile, the cookie-preferences toggle masked:

```bash
wp-ops update-snapshot https://imagewize.com \
  --out=.playwright/screenshots/update-round-2026-12-09/prod \
  --pages-file=.vibe/update-pages.txt --mask=.warder-preferences-toggle
# same again against http://imagewize.test into local-after/

wp-ops update-compare .../local-after .../prod --out=.../compare-prod
```

All 12 shots came back **0.000%** — live is pixel-identical to the tested stack. This check has a known blind spot worth naming: it cannot catch a regression that exists on *both* sides. If 7.2 had broken a footer identically in both environments, the diff would be a perfect 0.000% too. Only a real before/after against the pre-upgrade baseline catches that, and that baseline must be captured *before* deploying.

So the skill itself got fixed. [PR #161](https://github.com/imagewize/windfinder/pull/161), merged as version 1.3.1, makes two changes to the fast path:

1. **WordPress core never takes the fast path**, at any bump size — a core release changes rendering on every page and is routinely security-relevant, so a core round always gets the local before/after shots plus the production compare. The exclusion is deliberately unconditional: the changelog of a just-published release is exactly what an agent skims too fast on release day.
2. **Every fast-path round now ends with the production-vs-local compare** after deploy, instead of stopping at status checks. "`curl -sI` returning 200 proves the site is up, not that its layout survived" is now skill text, not just a lesson.

## What I'd do differently

Nothing broke, but two things are on the list:

1. **Reconcile the cooldown exception list.** The docs say `roots/*` is trusted; `composer.json` doesn't say that. Either add it (core releases are the one thing I always want immediately) or fix the docs. Drift between the two is how someone "fixes" a policy that was never actually in place.
2. **The lockstep pair belongs in the docs.** "Update Bedrock core" should read `composer update roots/wordpress roots/wordpress-no-content`, or the next person loses twenty minutes to a silent no-op.

Same-day core updates on a Composer-managed stack are unremarkable once the tooling stops fighting you — which is exactly the point of having the round written down somewhere.
