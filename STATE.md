# State
Updated: 2026-12-09 by Claude (Opus 5.5)

## Now

0.4.0 is the first tagged release (tag `0.4.0`): the `wp mai-arena-disqus preseed` command, updates from GitHub tags (PUC 6.0), `Requires PHP: 8.1`, and the fleet pass (exclusion list, PHPStan level 5 with a 22-error baseline, platform pinned to 8.1). Earlier copies have no updater, so 0.4.0 went to its one active site by hand. Smoke-tested on a local copy before release: the Disqus config on a post page was byte-identical to 0.3.0, and `preseed --dry-run` counted posts and failed cleanly when the API was unreachable.

## Next

- One production site has an inactive copy with the `Requires Plugins` header removed by hand, because that site dropped Disqus. Leave it alone; deleting it is Mike's call.

## Blocked / waiting on

Nothing.

## Verify

- `zsh ~/Plugins/.agents/audit.sh mai-arena-disqus` prints only the plugin name.
- `zsh ~/Plugins/.agents/stan-baseline.sh mai-arena-disqus check` reports no errors.
- `php <deployable-guard v1>/bin/deployable-guard check --root=.` prints OK.

## Gotchas

- No test suite and no npm build. PHPStan is the only automated check besides the guard.
- `wordpress-stubs` has no `WP_CLI` class, so the preseed command's `WP_CLI` calls sit in the PHPStan baseline.
- A dev `composer install` writes dev packages into `vendor/composer/installed.json`. Run `composer install --no-dev && composer dump-autoload --no-dev` before committing vendor.
