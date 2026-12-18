v1.5.1 / 2026-12-18
==================

  * Show the output of `theme push` when it fails, and stop the run there
  * Log out with `shopify auth logout`, which Shopify CLI 5 requires

v1.5.0 / 2026-12-18
==================

  * Run on Node 22 and install the latest Shopify CLI
  * Support the `theme push --json` output of Shopify CLI 5, as well as older versions
  * Stop with a clear error when `theme push` reports no theme
  * Delete the development theme at the end of the run
  * No longer install the deprecated `@shopify/theme` package


v1.2.1 / 2024-01-08
==================

  * Hotfix missing `--path` in `$SHOP_PULL_THEME` branch

v1.2.0 / 2024-01-05
==================

  * Migrated to Shopify CLI 3
  * Updated to lhci 0.13.1
  * Breaking: Deprecated app-id and app-password login options are no longer supported
