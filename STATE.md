# State
Updated: 2026-12-08 by Claude (Opus 5.5)

## Now

No release has been tagged yet. 0.4.0 is in `CHANGES.md` as `(TBD)`: the `wp mai-arena-disqus preseed` command, updates from GitHub tags (PUC 6.0), and `Requires PHP: 8.1`. `develop` also carries the fleet "current and consistent" pass: the fleet exclusion list in `.distignore` and `.gitattributes`, PHPStan at level 5 with a day-one baseline (22 errors), `config.platform.php` pinned to 8.1, and `mai-sites.json` gitignored.

## Next

- First release (0.4.0) from the Group B walk in the fleet plan, when Mike approves it.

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
