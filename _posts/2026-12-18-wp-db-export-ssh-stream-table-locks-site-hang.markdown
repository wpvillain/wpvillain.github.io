---
layout: post
title: "A WordPress Database Backup Over SSH Hung a Live Site for Two Minutes: mysqldump Table Locks on a Slow Link"
description: "Streaming wp db export through SSH on a slow connection held mysqldump's table locks for minutes and stalled WordPress. How we found it and the server-side fix."
date: 2026-12-18 18:00:00 +0700
categories: wordpress devops wp-cli
tags: [wordpress, wp-cli, mysql, mariadb, backup, trellis, ssh, performance]
---

We took a database backup of a production WordPress site over SSH, and the site stopped answering. Pages took up to **120 seconds**, server load sat at **0.00**, and nginx logged `upstream timed out` for every visitor. Killing one process fixed it in seconds. Here is why a backup can do that, and the change we made to our backup tooling.

## What we saw

We were about to swap the home page for a Christmas landing page, so we ran a backup first: `wp-ops db-backup imagewize.com production`. From Bangkok, the production server (Hetzner) is a slow link: about 70 KB/s for this transfer.

A few minutes in, `curl https://imagewize.com/` timed out at 15 seconds. The server still answered ping and SSH. On the server:

```bash
uptime
# load average: 0.00, 0.04, 0.04

tail -3 /srv/www/imagewize.com/logs/error.log
# upstream timed out (110: Connection timed out) while reading response header from upstream
```

Load was zero, so nothing was working hard. PHP-FPM workers were waiting. The only unusual process was `mariadb-dump`. We killed it, and the next request returned 200 in 2.4 seconds. (The first thought in the room was a firewall. It wasn't: ping and SSH worked throughout, and the site recovered the moment the dump died.)

## Why a dump can freeze WordPress

The backup script ran this, with the output piped back through SSH into a local gzip:

```bash
ssh web@example.com "cd /srv/www/example.com/current && wp db export - --path=web/wp" | gzip > backup.sql.gz
```

`wp db export` calls `mysqldump` (here `mariadb-dump`). By default mysqldump takes a **read lock on every table** (`--lock-tables`) so the dump is consistent, and holds it until the dump finishes.

The dump's speed is then set by how fast the other end of the pipe reads. Over a slow link, mysqldump blocks writing to a full pipe, and the locks stay held the whole time. WordPress writes constantly (sessions, options, transients, cron), and every write waits behind the lock until PHP-FPM times out. With the connection at 70 KB/s the dump of a 12 MB gzipped database ran for minutes.

The same export written to a file on the server took **1.3 seconds**. The problem was never the dump. It was tying the dump's lifetime to the network.

## The fix: dump to a file on the server, then download

Two changes:

1. **Dump on the server first**, into a temp file, then transfer the finished file. The locks last as long as disk speed allows, not network speed.
2. **Use `--single-transaction`**, which reads a consistent InnoDB snapshot without table locks at all.

```bash
REMOTE_TMP=$(ssh web@example.com "mktemp /tmp/wp-ops-dump.XXXXXX")

ssh web@example.com \
  "set -o pipefail; cd /srv/www/example.com/current && nice -n 10 wp db export - --single-transaction --path=web/wp | gzip > '$REMOTE_TMP'"

ssh web@example.com "cat '$REMOTE_TMP'" > backup.sql.gz
ssh web@example.com "rm -f '$REMOTE_TMP'"
```

`nice -n 10` keeps the dump from competing with PHP for CPU. Afterwards, check the archive and the footer, because a cut-off dump is still a valid gzip:

```bash
gzip -t backup.sql.gz
gzip -dc backup.sql.gz | tail -n 3 | grep -- '-- Dump completed'
```

`--single-transaction` only protects InnoDB tables. A MyISAM table in the same database would still lock, though now only for disk-speed time. Modern WordPress installs are InnoDB throughout, but check if you run old plugins that create their own tables.

## Test results

We ran the new script against the same production site:

→ Server-side dump: about 40 seconds
→ Site during the dump: 200 in 2.5 seconds
→ Download: 3 minutes on the same slow link, with no effect on the site
→ Temp file on the server afterwards: none

## The tooling change

We maintain [wp-ops](https://github.com/imagewize/wp-ops), the CLI we use for Trellis/Bedrock maintenance. The fix is in release **5.51.1**: `db-backup` and `db-pull` now dump to a server-side temp file with `--single-transaction`, and `wp-db-backup` (which also runs locally) keeps streaming but adds `--single-transaction`.

If you have your own backup scripts, search them for `wp db export -` or `mysqldump` piped into `ssh`, `gzip` or `curl`. Any dump whose output goes over a network is holding its locks for as long as that network takes.

## The link you don't control

Whatever your server's connection, the one on your side is the part you don't control. A laptop on hotel wifi, a VPN or a long route like ours changes how long the pipe stays full. Dumping to disk first removes that variable from the production database entirely.
