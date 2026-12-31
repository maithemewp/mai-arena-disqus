# State
Updated: 2026-12-30 by Claude (Opus 5.6)

## Now

0.4.1 is released (tag `0.4.1`): on PHP older than 8.1 the plugin turns itself off with a Dashboard notice instead of a fatal. No local site links the plugin, so it had no smoke test.

0.4.0 was the first tagged release (tag `0.4.0`): the `wp mai-arena-disqus preseed` command, updates from GitHub tags (PUC 6.0), `Requires PHP: 8.1`, and the fleet pass (exclusion list, PHPStan level 5 with a 22-error baseline, platform pinned to 8.1). Earlier copies have no updater, so 0.4.0 goes to its five active sites by `mai-sites push` (gitignored `mai-sites.json` lists them). Every server copy matched main 9106c19 with no server edits, and each site runs PHP 8.5 with Disqus Conditional Load active. Smoke-tested on a local copy before release: the Disqus config on a post page was byte-identical to 0.3.0, and `preseed --dry-run` counted posts and failed cleanly when the API was unreachable.

## Next

- Mike: the plugin should be active wherever it exists, and deleted wherever it is inactive. On 2026-12-09 the two production sites that dropped Disqus had the plugin deleted and the Disqus plugins uninstalled, settings included. One wants no comments; the other moved to native WordPress comments for recipe ratings.
- 0.4.0 push to the five active sites is handed to Mike; confirm with `mai-sites plugins list arena`.

## Blocked / waiting on

Nothing.

## Verify

- `php <deployable-guard v1>/bin/deployable-guard check --root=.` prints OK.

## Gotchas

- No test suite and no npm build. PHPStan is the only automated check besides the guard.
- `wordpress-stubs` has no `WP_CLI` class, so the preseed command's `WP_CLI` calls sit in the PHPStan baseline.
- A dev `composer install` writes dev packages into `vendor/composer/installed.json`. Run `composer install --no-dev && composer dump-autoload --no-dev` before committing vendor.
