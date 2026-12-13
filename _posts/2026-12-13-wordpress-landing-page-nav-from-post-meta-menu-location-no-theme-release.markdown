---
layout: post
title: "Stop Shipping a Theme Release for Every Landing Page Nav: Post Meta and a Menu Location"
seo_title: "WordPress header nav per landing page without a theme release: post meta box, register_nav_menus and a Walker_Nav_Menu"
description: "Five landing pages in one day meant five theme releases, only to add header anchors. I moved the anchors into post meta and the site-wide links into a menu location, with the old slug map as fallback. Here is the code and what bit me."
date: 2026-12-13 16:00:00 +0700
categories: wordpress sage devops
tags: [wordpress, sage, acorn, block-themes, post-meta, nav-menus, walker, composer, packagist, trellis]
case_category: devops
case_status: documented
---

*Every new landing page on my Sage theme needed a PHP change, only so the sticky header could show "Signalen / Werkwijze / Tarief / FAQ" for that page. Five pages in one day meant five branches, five version bumps and five deploys. I moved that data out of the theme and into WordPress, and a new page now gets its header without a release.*

## What was wrong

The Dutch landing pages on imagewize.com use a header with in-page anchors. Each page has its own section ids, so a shared list would leave dead links. I had solved that with a slug map in `app/filters.php`:

```php
$sets = [
    'nl-wordpress-website-gehackt' => [
        'links' => [['#signalen', 'Signalen'], ['#werkwijze', 'Werkwijze'], ['#tarieven', 'Tarief'], ['#faq', 'FAQ']],
        'cta' => ['#aanvragen', 'Vraag hulp aan', 'Hulp'],
    ],
    // one entry per page...
];
```

Content that changes per page lived in code. On the day I built the speed, fixed-price, takeover, hacked and restore pages, each one needed a theme release (4.15.1 to 4.15.4) before it could go live. The mobile menu already read a WordPress menu location, so only the desktop header was stuck in PHP.

## The split

Two kinds of links, two homes:

→ **Site-wide links** (the "all services" link) go into a menu location, edited under Appearance > Menus.
→ **Per-page anchors and the CTA** go into post meta on the page itself, because only that page knows its own section ids.

The old slug map stays as a fallback, so nothing breaks while pages migrate.

## Part 1: a menu location and a small Walker

Register the location next to the existing one:

```php
register_nav_menus([
    'primary_navigation' => __('Primary Navigation', 'sage'),
    'nl_navigation' => __('NL Header Navigation', 'nynaeve'),
    'nl_mobile_navigation' => __('NL Mobile Navigation', 'nynaeve'),
]);
```

The header classes are Tailwind utilities, so I render the menu with a Walker that emits bare links and no `<ul>`:

```php
class NlHeaderMenuWalker extends \Walker_Nav_Menu
{
    public function start_lvl(&$output, $depth = 0, $args = null) {}
    public function end_lvl(&$output, $depth = 0, $args = null) {}

    public function start_el(&$output, $item, $depth = 0, $args = null, $id = 0)
    {
        $current = in_array('current-menu-item', (array) $item->classes, true);

        $output .= '<a class="hidden py-3 text-sm font-medium no-underline hover:text-(--ws-navy) lg:inline-block '
            .($current ? 'text-(--ws-navy)' : 'text-(--ws-muted)').'" href="'.esc_url($item->url).'"'
            .($current ? ' aria-current="page"' : '').'>'.esc_html($item->title).'</a>';
    }

    public function end_el(&$output, $item, $depth = 0, $args = null) {}
}
```

In the Blade header, use the menu when one is assigned and keep the hardcoded link otherwise:

{% raw %}
```php
@if (has_nav_menu('nl_navigation'))
  {!! wp_nav_menu(['theme_location' => 'nl_navigation', 'container' => false, 'items_wrap' => '%3$s', 'walker' => new \App\NlHeaderMenuWalker(), 'echo' => false, 'depth' => 1, 'fallback_cb' => false]) !!}
@else
  <a href="{{ home_url('/nl/') }}">&larr; Alle diensten</a>
@endif
```
{% endraw %}

`items_wrap => '%3$s'` drops the `<ul>` wrapper. Without it WordPress adds a list around links that are meant to sit in a flex row.

## Part 2: anchors and CTA from post meta

Two meta keys, one text format each, so a human can type them in a plain box:

→ `_nl_nav_links`: one `#anchor|Label` per line
→ `_nl_nav_cta`: `#anchor|Label` or `#anchor|Label|Short label` (the short one shows below 640 px)

The parsers only accept in-page anchors. A page editor cannot put an external URL or a `javascript:` link in the header this way:

```php
function parse_nl_nav_links(string $raw): array
{
    $links = [];

    foreach (preg_split('/\R/', $raw) ?: [] as $line) {
        [$href, $label] = array_pad(array_map('trim', explode('|', $line, 2)), 2, '');

        if (preg_match('/^#[A-Za-z0-9_-]+$/', $href) && $label !== '') {
            $links[] = [$href, sanitize_text_field($label)];
        }
    }

    return $links;
}
```

`webshop_nav()` reads the meta first and falls back **per half**. A page with links in meta but no CTA keeps its anchors and gets the CTA from the slug map:

```php
$nav = $sets[$slug] ?? $default;

if (is_page()) {
    $links = parse_nl_nav_links((string) get_post_meta(get_queried_object_id(), '_nl_nav_links', true));
    $cta = parse_nl_nav_cta((string) get_post_meta(get_queried_object_id(), '_nl_nav_cta', true));
    $nav = ['links' => $links ?: $nav['links'], 'cta' => $cta ?: $nav['cta']];
}

return apply_filters('nynaeve/webshop_nav', $nav, $slug);
```

The editing UI is a classic meta box on pages, not a block-editor sidebar panel. It is a textarea, a text input, a nonce and a `save_post_page` handler. For two plain-text fields that is less code than a JS panel, and it works in any editor. The save handler checks the nonce, skips autosaves, checks `current_user_can('edit_post')` and deletes the meta when the field is empty, so an empty box means "use the fallback".

## Getting the data onto each environment

The meta and the menu live in the database, so deploying the theme does not carry them. Page IDs also differ between local and production (the "hacked" page is 14821 locally and 14837 on production), so the setup script matches pages by slug:

```php
foreach ($sets as $slug => [$links, $cta]) {
    $p = get_page_by_path($slug);
    if (! $p) { echo "MISSING page: $slug\n"; continue; }
    update_post_meta($p->ID, '_nl_nav_links', $links);
    update_post_meta($p->ID, '_nl_nav_cta', $cta);
}

$menu = wp_get_nav_menu_object('NL Header Navigation');
$id = $menu ? $menu->term_id : wp_create_nav_menu('NL Header Navigation');
wp_update_nav_menu_item($id, 0, [
    'menu-item-title' => '← Alle diensten',
    'menu-item-url' => home_url('/nl/'),
    'menu-item-status' => 'publish',
    'menu-item-type' => 'custom',
]);

$loc = get_nav_menu_locations();
$loc['nl_navigation'] = $id;
set_theme_mod('nav_menu_locations', $loc);
```

I ran it through `wp eval-file`, as a dry run first (it prints "would set" per page and writes nothing until `NL_NAV_APPLY=1` is set), then for real:

```bash
ssh web@imagewize.com 'cd /srv/www/imagewize.com/current && wp eval-file - --path=web/wp' < nl-nav-setup.php
```

The script stops early if the `nl_navigation` location is not registered, so it cannot run before the theme release is deployed.

## What I checked, and what bit me

**Proving the meta drives the header, not the fallback.** After the setup, the header HTML was identical to before, because I had copied the old slug-map values into the meta. That proves nothing. So on one page I changed a label to `TESTLABEL`, fetched the page, found the string in the markup, and put the real value back. The slug map could not have produced that string.

**A stale Packagist tag.** The release before this one, `v4.15.3`, was tagged on the wrong commit and Packagist cached it. Packagist never forgets a tag, so `composer update` installed the 4.15.2 code under the 4.15.3 version number. The fix was to release 4.15.4 with no code changes. For this release I compared the commit hash Packagist reported with `git rev-parse` on the tag before running `composer update`, and the lock file showed the right commit.

**Composer wipes the built theme.** The update replaced the whole theme directory, so `vendor/` and `public/build/` were gone and the site would have thrown a white screen until `composer install` and `npm run build` ran again.

## What I did not do

The per-slug entries in `webshop_nav()` are still in the theme, and so is the mobile fallback list. I kept them so that a page without meta does not lose its header. Removing them is a second release, once every page has its meta on production. I have also only looked at the rendered HTML on production, not tested the header with a screen reader.

If your landing pages have per-page data that lives in a PHP array keyed by slug, that array is a release waiting to happen on every new page. Which of yours is it?
