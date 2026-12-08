# MageSuite_WidgetSalebar

## Overview

- Module: `MageSuite_WidgetSalebar`
- Namespace: `MageSuite\WidgetSalebar`
- Package: `creativestyle/magesuite-widget-salebar`
- GitLab repo: `magesuite/widget-salebar`
- Project: reusable MageSuite module
- Depends on (none declared in `module.xml`):
  - `MageSuite_Frontend`: `Model\Config\EncodedWidgetParamsConfig`, which base64-encodes `salebar_text` to allow emojis (LP-2909)
  - `Magento_Widget`, `Magento_Cms`, `Magento_PageCache`: widget, CMS template filter and WYSIWYG config, page cache TTL
  - theme-creativeshop: JS component `mgsSalebarWidget` (`src/MageSuite_WidgetSalebar/web/js/salebar-widget.ts`, countdown and offsets for fixed elements) and `css/salebar-widget.css`

## Summary

Adds the "Salebar" widget (`salebar_widget`), a coloured promo bar rendered server-side into the `salebar.wrapper` container at the top of `page.wrapper`, with WYSIWYG text, optional whole-bar link, CSS modifier and an optional countdown (`%TIMER%`). When the timer runs out the bar switches to an alternative text or disappears, and the full page cache TTL is lowered so cached pages flip at the right time. The container is removed on checkout and order print pages.

## Features

### 1. Salebar widget, server-side rendering (MGS-5240)

- Why: the bar was rendered by JS after load and caused CLS
- Entry: `etc/widget.xml`, `Block/Widget/Salebar.php`, template `view/frontend/templates/widget/salebar.phtml`, admin editor `Block/Widget/Salebar/Text.php`; container in `view/frontend/layout/default.xml`, removed in `checkout_index_index.xml`, `sales_order_print.xml`
- Config: theme `view.xml` vars `related_fixed_elements` (empty), `fixed_elements_breakpoint` (`1024`), `default_background_color` (`#ffffff`), `default_text_color` (`#000000`)
- Logic:
  - `%TIMER%` is replaced by `<span class="cs-salebar-widget__countdown">`, `<p>` tags are stripped, text goes through the CMS template filter
  - the JS component is initialised only when a timer runs or `related_fixed_elements` is set; without a timer the bar gets `--loaded` at once
- Gotchas:
  - `Salebar::toHtml()` calls `_toHtml()` directly and filters the whole output: block HTML cache, `_beforeToHtml`/`_afterToHtml` and the `view_block_abstract_to_html_*` events are skipped
  - both texts are printed unescaped (intended: WYSIWYG HTML from admins); the `timerDate`, selector and breakpoint values in the `x-magento-init` JSON are printed unescaped too

### 2. Timer and text after countdown (RK-2550)

- Why: the client schedules a text change for promotions without a visible countdown, and the bar must not go blank
- Entry: `Salebar::isSalebarActive()`, `isTimerRunning()`, `isTimerExpired()`, `Model/StoreTime.php`
- Logic:
  - `salebar_timer` (`YYYY-MM-DD HH:MM:SS`) is read in the configured store timezone (`general/locale/timezone`) and needs `use_timer` = Yes
  - expired timer: `salebar_timer_text_after_countdown` is rendered without timer; empty → nothing renders
  - running timer: both texts are rendered, the JS swaps them at the deadline; leaving `%TIMER%` out switches text with no visible countdown
- Gotchas:
  - the widget label says "CET timezone", the code uses the store timezone
  - widget instances saved before the after-countdown parameter existed (`null`) fall back to the main text in the finished span

### 3. Page TTL lowered before the deadline (MGS-5240, RK-2550)

- Entry: `Plugin/Framework/View/Layout/LowerPageTtlWhenTimerEndSoon.php`, after `Magento\Framework\View\Layout::getOutput`, `etc/frontend/di.xml`, sortOrder 10
- Logic:
  - `isTimerRunning()` stores the earliest deadline in the registry key `salebar_timestamp`
  - for cacheable pages with a public `max-age`, sets `max-age` to the seconds left when that is below `min(page cache TTL, current max-age)`; no-cache headers when already passed
- Gotchas:
  - works only when the template runs in the same request; output served from another cache layer does not register the deadline

## Known inaccuracies

- `etc/changelog.xml` cites MGS-5249 (an enhanced-ecommerce performance ticket) for the TTL and SSR work done under MGS-5240; LP-2909 is not listed
- `module.xml` has no sequence, although the module needs `MageSuite_Frontend`, `Magento_Widget`, `Magento_Cms`, `Magento_PageCache`

## Tests

- `Test/Integration/Block/Widget/SalebarTest.php`: expired timer with and without after-text, running timer registers the deadline, attribute escaping
- `Test/Integration/Plugin/Framework/View/Layout/LowerPageTtlWhenTimerEndSoonTest.php`: TTL lowered, no-cache after the deadline, non-cacheable page untouched
- `vendor/bin/phing tests:integration -Dfolder=vendor/creativestyle/magesuite-widget-salebar/Test/` (run as in `mgs-cli`)
- Not covered: the JS countdown and text swap
