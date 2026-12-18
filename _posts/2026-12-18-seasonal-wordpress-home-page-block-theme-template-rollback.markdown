---
layout: post
title: "A Seasonal WordPress Home Page You Can Switch Off: Christmas Templates in a Sage Theme, with a One-Step Rollback"
description: "How we built a Christmas home page as a separate page template, injected the animation through a render_block filter, and what broke on the way to production."
date: 2026-12-18 20:00:00 +0700
categories: wordpress sage nynaeve
tags: [wordpress, sage, acorn, blade, gutenberg, composer, trellis, nynaeve]
---

For the last two weeks of December we replaced the imagewize.com home page, and its Dutch counterpart, with a Christmas landing page: a night sky, a moon that doubles as the checkup card, Santa's sleigh crossing the hero, blinking lights and a red closing band with the contact form. After January 2 it all has to disappear again without a trace. This is how we built it so that "switch back" is one setting, and the two things that went wrong on the way to production.

## The design constraint: a rollback that doesn't need a redeploy

We run [Nynaeve](https://github.com/imagewize/nynaeve), our Sage/Acorn hybrid theme (Blade, Tailwind v4, Vite), distributed as a Composer package. Editing the existing home page content in place would make the rollback a database restore. A new theme release for the rollback would make it a deploy. We wanted neither.

So the seasonal page is its own **page template** pair, `template-christmas` (English) and `template-christmas-nl` (Dutch). The pages themselves keep their IDs and URLs. Going live means assigning the template and importing the new block content. Going back means assigning the old template and re-importing the saved content:

```blade
{{-- resources/views/template-christmas.blade.php --}}
{{--
  Template Name: Christmas Home
  Seasonal home (Dec 18 - Jan 2). To switch back, assign the page its previous template.
--}}

@extends('layouts.app')

@section('content')
  @while(have_posts()) @php(the_post())
    @includeFirst(['partials.content-page', 'partials.content'])
  @endwhile
@endsection
```

Before the swap we exported the live content of both pages into the repo as `.html` files. That is the rollback: the previous template plus those files.

## Scoping: one body class

Everything seasonal hangs off a body class, so none of it can leak onto other pages:

```php
function is_christmas_template(): bool
{
    return is_page() && str_contains((string) get_page_template_slug(), 'template-christmas');
}

add_filter('body_class', function (array $classes) {
    if (is_christmas_template()) {
        $classes[] = 'page-christmas';
    }

    return $classes;
});
```

The stylesheet is its own Vite entry, loaded only when that template is active. Tokens (colors, the Fraunces display font, band backgrounds) live under `body.page-christmas main`. The theme's global button rules needed `:not(.page-christmas)` added in four places, otherwise the Christmas buttons turned theme-blue.

## The decoration is not in the page content

The snow, the light string, the sleigh and the reindeer are SVG and CSS animation. We did not want that markup in `post_content`: it would be noise in the editor, it would travel with every export, and it would still be there after the switch back.

Instead, the page content is plain core blocks with class contracts. The hero is a group with the class `xm-hero`, the closing band one with `xm-close`. A `render_block_core/group` filter finds those groups and injects a Blade partial right after the opening tag:

```php
add_filter('render_block_core/group', function (string $html, array $block) {
    if (! is_christmas_template()) {
        return $html;
    }

    $classes = ' '.($block['attrs']['className'] ?? '').' ';
    $part = str_contains($classes, ' xm-hero ') ? 'hero'
        : (str_contains($classes, ' xm-close ') ? 'close' : null);

    if ($part === null) {
        return $html;
    }

    $decor = \Roots\view('partials.christmas-decor', ['part' => $part])->render();

    // After the opening tag, so the decoration sits behind the content (z-index in CSS).
    return preg_replace('/^(\s*<div[^>]*>)/', '$1'.addcslashes($decor, '\\$'), $html, 1) ?? $html;
}, 10, 2);
```

One bug here cost us time: our first regex was `/^(<div[^>]*>)/` and nothing was injected. Block HTML starts with a newline, so the pattern needs `^\s*`. Also escape the replacement with `addcslashes`, because SVG markup can contain `$` and `\` sequences that `preg_replace` would treat as backreferences.

Motion respects `prefers-reduced-motion`: with it set, the sleigh is parked.

## Validating the content before it touches production

The page content is a Gutenberg draft file imported with `wp-ops import-page-draft`. Before importing, we validate it with [wp-pattern-sentinel](https://github.com/imagewize/wp-pattern-sentinel), which loads the content in the block editor and reports blocks that fail validation. Both drafts passed with 0 failures, 0 errors and 0 warnings.

On a local database pulled from production, Sentinel's login failed with "unexpected URL after submit" even with the right password. The cause was production's `wp-2fa` plugin coming along with the database and showing its enforcement screen after login. Deactivating the plugin locally fixes it; we added that to our Sentinel helper script.

## What went wrong

**1. The first release broke the production deploy.** Version 4.17.0 passed locally and failed on production at `wp acorn optimize` with `Call to undefined method InputDefinition::setIgnoreExtraArguments()`.

The theme carries its own `vendor/` with Symfony Console 8.1.10. The site root had 8.2.0. When Acorn builds its caches from scratch, which only happens on a fresh release directory, the `InputDefinition` class loaded from the theme's copy and `HelpCommand` from the root copy, and the two versions didn't match. The old release had cached files, so locally and on the running site it never showed up.

Production stayed on the previous release, and the site kept answering 200. The fix, in 4.17.1, was `composer update` for the theme's `symfony/*` packages, so both copies are 8.2.x. We verified it on the failed release directory by running `composer install --no-dev` and then `wp acorn optimize` from empty caches before redeploying.

If you ship a Sage theme with its own `vendor/` into a Bedrock/Trellis site, keep the Symfony packages aligned with the root `composer.lock`. And test `wp acorn optimize` from empty caches, not just on a warm site.

**2. The Dutch form was missing a line.** The templates first shipped without the contact form the current Dutch home has. We added Contact Form 7 shortcodes to the closing band in 4.17.1. Then we noticed that the Dutch form itself, unlike the English one, had no WhatsApp line, so we added it to the form template.

**3. Our own backup hung the site** while we were taking the pre-swap backup. That one has [its own post]({% post_url 2026-12-18-wp-db-export-ssh-stream-table-locks-site-hang %}).

## The result

→ Two new page templates and one CSS entry, scoped by a body class
→ Page content in core blocks only, with the animation injected at render time
→ Production swap: import two drafts, assign two templates, flush caches
→ Rollback: assign the previous templates and re-import the two saved `.html` files, no deploy needed

Both live pages returned 200 at 1440 px with no horizontal scroll and no console errors. We did not measure conversions yet, so we can't say whether the seasonal page beats the normal one. We'll know after January.

If you build seasonal or campaign pages in a block or Sage theme, do you keep them as templates, as patterns, or as separate pages?
