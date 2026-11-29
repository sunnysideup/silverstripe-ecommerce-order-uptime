# Changelog

## [Unreleased] — from start to 21dfe06 (2026-11-29)

### Added
- Initial release of the Order Uptime module. It checks whether your shop is receiving a normal number of orders by comparing recent order submissions with the same time of day over the previous several weeks.
- A monitoring endpoint at `/orderstatuslogsubmitted-monitor/check`. It returns a verdict of `normal`, `above_expected`, `below_expected` or `insufficient_data`.
  - It responds with HTTP 503 when orders are significantly lower than usual, so uptime tools such as Pingdom or DataDog can raise an alert.
  - If there is too little history to trust, the comparison window widens automatically (up to a configurable maximum) before the endpoint reports "insufficient data".
  - Optional `weeks`, `window` and `maxwindow` query parameters are capped to safe limits (at most 12 weeks and 24 hours) so a monitor cannot overload the database.
  - Admins get the full breakdown: counts, baseline statistics, widening attempts and z-score. Other allowed callers only get the verdict.
- Configurable settings for lookback weeks, window size, maximum window, minimum active weeks, z-score threshold and allowed IPs.
- Project scaffolding: documentation, contributing guide, licence, coding-standard, static-analysis and PHPUnit configuration, and GitHub CI and maintenance workflows.

### Fixed
- Clean-up of the monitor controller. A zero or negative window can no longer cause an endless widening loop. IP detection for allowlisted callers now uses the ecommerce module's trusted lookup instead of a header that could be forged.

### Dependencies
- Requires `silverstripe/framework` ^5.0 and `silverstripe/admin` ^2.0.
- Dev-only: `sunnysideup/sswebpack_engine_only` 5.x-dev, `silverleague/ideannotator`, `phpunit/phpunit` ^9.6, `squizlabs/php_codesniffer` ^3.7, `silverstripe/standards` ^1, `phpstan/extension-installer` ^1.3.
- The code uses classes from `sunnysideup/ecommerce` (`OrderStatusLogSubmitted`, `EcommerceCountry`), but it is not declared in `composer.json`.

### ⚠️ Review carefully
- **Access control:** the endpoint is open only to admins or to IPs in `allowed_ips`. The list is empty by default, so non-admins get a 403 until it is configured.
- **Missing dependency declaration:** `sunnysideup/ecommerce` is not in `composer.json`. The controller needs `OrderStatusLogSubmitted` and will fail without it.
- **Failing monitors:** the 503 response is intentional, but it will trigger alerts on any monitor pointed at the endpoint.
- **Dev tools in the repo:** `minimum-stability` is `dev`, and the template README files are still present.
