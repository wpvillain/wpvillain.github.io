---
layout: post
title: "December 2026 PHP Security Release: Patching PHP 8.5.14 on Trellis Servers (and the apt_package_state Gotcha)"
date: 2026-12-18 08:00:00 +0700
categories: wordpress php security
tags: [wordpress, php, security, trellis, bedrock, hosting, sury]
---

PHP shipped security releases on December 16: **8.2.37, 8.3.38, 8.4.29, 8.5.14, and 8.6.1**. We run [Roots Trellis](https://roots.io/trellis/) on Ubuntu 24.04 with `php_version: "8.5"`, so 8.5.14 was the one that mattered for us — and we patched both the development VM and production the same day. This post is the runbook we followed, including the one config gotcha that makes `trellis provision` silently *not* apply PHP patch releases.

## The gotcha: `apt_package_state: present` doesn't upgrade

Trellis installs PHP from [packages.sury.org](https://packages.sury.org/php/) as `php8.5-*` apt packages, and the `php` role installs them with `state: "{{ apt_package_state }}"`. Our `group_vars/all/main.yml` had:

```yaml
apt_package_state: present
```

`present` means "install if missing" — it **never upgrades** an already-installed package. So on a server that already has `php8.5-fpm 8.5.13` installed, a plain `trellis provision production --tags php` reports `ok` and changes nothing, even when Sury has published 8.5.14. That's exactly the trap: the provision looks green while the server stays vulnerable.

[Roots' write-up on the November release](https://roots.io/november-php-security-release-patching-php-on-trellis-servers/) covers the same process and suggests overriding per run:

```bash
trellis provision --extra-vars apt_package_state=latest --tags php production
```

We went one step further and made it permanent in `trellis/group_vars/all/main.yml`, so every future provision picks up new patch releases automatically (this is also the upstream Trellis default):

```diff
-apt_package_state: present
+# latest (not present) so provisioning upgrades php{{ php_version }}-* to new
+# security patch releases from packages.sury.org (e.g. PHP 8.5.14)
+apt_package_state: latest
```

One side effect to be aware of: `apt_package_state` is also used for the base packages in the `common` role (git, curl, imagemagick, …), so those track latest too on provision. That's standard Trellis behavior and desirable for security updates — but if you want base packages pinned while PHP floats, scope a separate variable to the `php` role instead.

## The runbook

1. **Confirm the server sees the new build.** On the server (or via the VM):

   ```bash
   sudo apt-get update && apt-cache policy php8.5-fpm
   ```

   You want the `Candidate:` line to be newer than `Installed:`. On our dev VM it showed `Installed: 8.5.13-5+...`, `Candidate: 8.5.14-1+debsuryorg24.04.1+1` — and we verified the noble amd64 repo on Sury serves `8.5.14-1+debsuryorg24.04.1+1` as well, so production gets the same build.

2. **Provision just the php role** (no `--extra-vars` needed anymore with the config change, but it doesn't hurt to keep it):

   ```bash
   cd trellis
   trellis provision --tags php development
   trellis provision --tags php production
   ```

3. **Verify on the server**:

   ```bash
   php -v                                  # PHP 8.5.14 (cli)
   systemctl is-active php8.5-fpm          # active
   dpkg -l "php8.5-*" | grep ^ii           # 8.5.14-1+debsuryorg24.04.1+1
   curl -s -o /dev/null -w "%{http_code}" https://imagewize.com   # 200
   ```

## What actually happened on our servers

- **Dev VM** (Lima, Ubuntu 24.04): `trellis provision --tags php development` upgraded PHP from 8.5.13 to **8.5.14** — CLI, FPM, and WP-CLI all report 8.5.14. Both local sites (`imagewize.test`, `demo.imagewize.test`) return HTTP 200.
- **Production** (188.245.200.144): `trellis provision --tags php production` finished `ok=25 changed=1 failed=0`. `php -v` → **PHP 8.5.14**, `php8.5-fpm` active, and the leftover `php8.4-fpm` service was stopped and disabled by the role's cleanup task. `https://imagewize.com` and `https://demo.imagewize.com` both return HTTPS 200.

## About the CVEs — upgrade anyway, but know the preconditions

The release fixes several critical-rated issues (PHP-FPM request smuggling, session serializer mismatch, partially overwritten session files, a timezone cache use-after-free). PHP notes most require non-default configuration. Trellis already avoids those conditions on recent versions:

- **Session upload progress** is off by default since Trellis v1.32.2 (`php_session_upload_progress_enabled: 'Off'` — we're on v1.33.0), and the new PHP releases turn it off by default too.
- **`fastcgi_keep_conn`** is not enabled in Trellis' Nginx templates (we checked — grep finds nothing), so the request-smuggling precondition isn't met. If you maintain custom Nginx includes, check your own.
- **PHP error log at startup** — Trellis doesn't configure one by default.

Plugins or custom config can change all of that, so patch regardless — but it's good to know your exposure was likely lower than the CVE headlines suggest.

## If you're on an older Trellis

Trellis older than v1.32.0 installs PHP from the Launchpad `ppa:ondrej/php`, which can lag days behind on new builds. This repo already uses the Sury `deb822_repository` with a pinned signing-key fingerprint — upgrading Trellis is what switched us to packages.sury.org, where builds land within hours of a PHP release.

## Summary

- PHP 8.5.14 (and 8.2.37/8.3.38/8.4.29/8.6.1) are security releases — patch all supported branches.
- On Trellis, set `apt_package_state: latest` (upstream default) in `group_vars/all/main.yml`, otherwise `state: present` means provisioning never upgrades an installed `php8.5-*` package.
- Verify with `apt-cache policy php8.5-fpm` before, `php -v` + `systemctl is-active php8.5-fpm` + an HTTPS 200 check after.
- On Trellis ≥ 1.32.2 the CVE preconditions (session upload progress, `fastcgi_keep_conn`) are already off by default — but don't rely on that, upgrade.

This is part of the maintenance we do for managed Trellis/Bedrock hosting at [Imagewize](https://imagewize.com) — security patching of PHP, Nginx and MariaDB, with before/after verification on every server. Running a Bedrock/Trellis stack and want someone to keep it patched? [Get in touch](https://imagewize.com/contact/).

---

*Find me on Mastodon at [@jfrumau@mastodon.social](https://mastodon.social/@jfrumau) if you've hit other Trellis/PHP upgrade quirks.*
