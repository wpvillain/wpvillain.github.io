---
layout: post
title: "Clone a Contact Form 7 Form with One WP-CLI eval-file Script"
seo_title: "Clone a Contact Form 7 form with WP-CLI: wp eval-file script that copies meta, unserializes _mail and gives the copy its own _hash"
description: "I needed a separate Contact Form 7 form for a new landing page, on local and on production, with different IDs on each. A 25-line wp eval-file script clones the form, and three details nearly broke the copy: serialized meta, backslashes and a shared _hash."
date: 2026-12-12 14:30:00 +0700
categories: wordpress wp-cli devops
tags: [wordpress, wp-cli, contact-form-7, cf7, eval-file, trellis, bedrock, devops, post-meta]
case_category: devops
case_status: documented
---

*A landing page needs its own Contact Form 7 form, because the mail has to say which page the lead came from. On a site with a local copy and a production copy, that means making the same form twice, under two different IDs. I did it with a short `wp eval-file` script instead of clicking through the admin, and it taught me three things about how CF7 stores a form.*

## Why a form per page

This week I rebuilt a Dutch WooCommerce speed page for imagewize.com. The contact form at the bottom already existed for a sister page ("Landing: NL 65 fix", ID 14059 on production). I could have pointed the new page at that form, but then every lead would arrive with "Bron: nl-woocommerce-webshop-optimalisatie" in the mail body, and I would not know which page produced it.

So the new page got its own form: same fields, same recipient, a different subject line and a different `Bron:` line.

## Why not the Duplicate link

CF7 has a Duplicate action in its form list, and for a one-off on one site I would use it. I did not, for two reasons:

1. **I needed the form twice.** The local site and production are separate databases, so the clone gets a different ID in each (14810 locally, 14819 on production). I had a page draft with a placeholder for the form ID and had to fill in the right one per environment.
2. **The edits belong in the same step.** The clone needs a new mail subject, a new `Bron:` line and a different submit label. Done by hand, twice, the two forms drift. Done in a script, they cannot.

## What a CF7 form actually is

A form is a post of type `wpcf7_contact_form`. The form template, the mail settings and the rest live in post meta. On my local copy a form has these keys:

```
_form  _mail  _mail_2  _messages  _additional_settings  _locale  _hash  _flamingo
```

`_mail` is a PHP array stored serialized: `subject`, `sender`, `body`, `recipient`, `additional_headers`, `attachments`, `use_html`, `exclude_blank`. Cloning a form is therefore "insert a post, copy the meta". Three details make that less trivial than it sounds.

## The script

```php
<?php
/**
 * Clone a Contact Form 7 form, meta and all.
 * Usage: wp eval-file clone-cf7.php <source-id> "<new title>" --path=web/wp
 */
[$source_id, $title] = $args + [null, null];

$source = $source_id ? get_post((int) $source_id) : null;
if (! $source || $source->post_type !== 'wpcf7_contact_form' || ! $title) {
    WP_CLI::error('Usage: wp eval-file clone-cf7.php <cf7-form-id> "<new title>"');
}

$new_id = wp_insert_post([
    'post_type'    => 'wpcf7_contact_form',
    'post_status'  => 'publish',
    'post_title'   => $title,
    'post_content' => $source->post_content,
], true);
if (is_wp_error($new_id)) {
    WP_CLI::error($new_id->get_error_message());
}

foreach (get_post_meta($source->ID) as $key => $values) {
    // _hash identifies a form to CF7; a copy would share it with the source.
    if (in_array($key, ['_edit_lock', '_edit_last', '_hash'], true)) {
        continue;
    }
    // get_post_meta() without a key returns raw serialized strings:
    // unserialize, then slash so update_post_meta() keeps backslashes.
    update_post_meta($new_id, $key, wp_slash(maybe_unserialize($values[0])));
}

// Let CF7 mint a fresh hash for the clone.
WPCF7_ContactForm::get_instance($new_id)->save();

WP_CLI::success("Cloned form {$source->ID} to {$new_id}: [contact-form-7 id=\"{$new_id}\" title=\"{$title}\"]");
```

Run it:

```bash
wp eval-file clone-cf7.php 14059 "Landing: NL speed" --path=web/wp
# Success: Cloned form 14059 to 14819: [contact-form-7 id="14819" title="Landing: NL speed"]
```

It prints the shortcode, ready to paste into the page. `$args` is how `wp eval-file` hands positional arguments to the script.

## The three details

**1. Serialized meta must be unserialized first.** `get_post_meta($id)` without a key returns every value as the raw string stored in the database. Hand the `_mail` string straight to `update_post_meta()` and WordPress stores it as a string, not as an array. I tested it: copying `_mail` that way gave me back a `string` where CF7 expects an array. `maybe_unserialize()` before the update fixes it, and WordPress serializes the array again on write.

**2. `update_post_meta()` strips backslashes.** It unslashes its input, the way WordPress core does for `$_POST` data. I tested it with `'a\b'`: without `wp_slash()` I read back `ab`, with it `a\b`. None of my forms needed a backslash, so this did not visibly bite. A form template with a regex pattern or an escaped character in a mail body would have lost them silently, which is why `wp_slash()` is in the script.

**3. A copied `_hash` is a shared `_hash`.** I found this one after the fact. My first version copied every meta key, and CF7 6.2.6 stores a hash per form, and its newer shortcodes use that hash as the form ID. After my clone, the source form and the copy had the identical hash, on local and on production. Numeric IDs in a shortcode still worked, so nothing looked wrong. A shortcode that uses the hash could resolve to either form (I did not test that lookup).

The fix is two lines: skip `_hash` while copying, then call `save()` on the new form object, which generates a fresh one without touching the content. I checked it on the production source form: 7 meta keys identical, hashes `8eb940a` and `a1ccfb6`. Then I deleted the test form.

## Editing the clone without silent failures

The clone still carries the source's subject line and submit label. I changed them with `str_replace()` and learned that it never complains. My local script replaced the submit label `[submit "Vraag mijn fix aan"]`. On production the same label read `[submit "Vraag je fix aan →"]`, because the two templates had drifted apart, and the replace matched nothing. No error, no warning.

I only caught it because the script printed the form template afterwards. The version I would keep counts the replacements:

```php
<?php
$id   = 14819;
$form = get_post_meta($id, '_form', true);
$new  = str_replace('[submit "Vraag je fix aan →"]', '[submit "Vraag audit aan"]', $form, $count);

if (! $count) {
    WP_CLI::error('Submit label not found: the form template differs here.');
}

update_post_meta($id, '_form', wp_slash($new));
```

The fourth argument of `str_replace()` is the number of replacements made. An edit that changes nothing should fail loudly.

The mail settings follow the same pattern: read `_mail`, change `subject` and `body` in the array, write it back. Mine ends with `Bron: nl-woocommerce-snelheidsoptimalisatie (speed landing page)`.

## Getting the script to each environment

This part depends on your setup. For me it was:

- **Local (Trellis on Lima):** host files sync into `/srv/www/imagewize.com/current/`, so I drop the script in the site root and run it inside the VM: `trellis vm shell --workdir /srv/www/imagewize.com/current -- wp --path=web/wp eval-file clone-cf7.php 14059 "Landing: NL speed"`.
- **Production:** `scp` the file to `/tmp`, run `wp eval-file /tmp/clone-cf7.php ...` over `ssh` from the WordPress root, and delete it afterwards. I did not pass `--user`.

The IDs differ per environment, so I put a `FORM_ID` placeholder in the page draft and replaced it per environment at import time (14810 local, 14819 production).

## What I did and did not check

- **Checked:** the clone matches its source on every meta key except the hash, the two hashes differ, and the form renders on the page with its fields and the new submit label.
- **Not checked at the time of writing:** a test submission through the production copy. The mail settings are copied from a form that works, but I have not yet seen a lead arrive from the new form.
- **Not tested:** CF7 versions other than 6.2.6, and forms with file attachments or Flamingo settings beyond the `_flamingo` key that gets copied as-is. The recipient also gets copied, which is what I wanted. If you clone a form to give a client their own copy, change it.

## What I would do differently

Take a database backup before you write to production, even for a script this small. I exported the database before touching anything on this one. A script that inserts one post and copies eight meta keys is unlikely to hurt, but the `_hash` slip shows that a plausible-looking clone can still be wrong in a way nothing reports.
