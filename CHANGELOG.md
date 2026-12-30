# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/)
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.2.0-alpha] - unreleased

This is an alpha version! The changes listed here are not final.

### Added
- Connection: Warn when the site cannot verify WordPress.com's SSL certificate, and stop recommending a reconnect that cannot fix a failed request.

### Changed
- Admin menu: Draw the Jetpack menu icon on WordPress 7.2 and later as an outline with filled bolts, at the same size as the new line icons.
- Connection: Explain in Site Health when WordPress.com gets an unexpected response from the site, instead of offering a reconnect that cannot fix it.
- Connection: Show the site as disconnected on the Connectors card as soon as disconnecting it succeeds.
- Connection: Warn before the connection owner is demoted on the Users screens, with the option to transfer the connection first, and hand the connection to another connected administrator when the owner is deleted.
- Connection: When the connection owner is no longer an administrator, hand the connection to another connected administrator where the site allows it.
- My Jetpack: Show what your plan includes in a feature's details on the Features tab, instead of free and paid tiers, when you already pay for it.
- Premium Analytics: Let the Top performing products widget on the WooCommerce tab list products from the store's own data.
- Premium Analytics: Show the Payment status widget as unavailable on a store that reports only from its own data, since only WordPress.com reports paid and unpaid sales, and show the connect message instead of an error on a store not connected to WordPress.com.
- Settings: Describe the admin bar chart setting as daily views for the last 7 days.
- Update package dependencies.

### Removed
- Premium Analytics: Stop naming Arqam360 Cookie Consent Banner in the visitor consent card, now that it is closed on WordPress.org.

### Fixed
- Dashboards: Stop pages from flashing and zooming in when opened from another admin page.
- Premium Analytics: Line the leaderboard column headings up with their figures.
- Premium Analytics: Show a funnel-shaped loading state in the store conversion rate widgets, so they no longer change shape when the data arrives.
- Premium Analytics: Stop offering a retry in Traffic widgets when a retry can't load the data.
- Sync: Stop the plugin and theme file editors from emptying a file when WordPress reverts a rejected edit.
- Translate the Stats menu label the same way as the classic Stats menu, so French shows "Statistiques" again.

## [2.1.0] - 2026-12-18
### Changed
- Admin bar: Show a 7-day views chart, with views and visitors on hover, instead of the 48-hour chart. [#56017]
- Admin menu: Draw a smaller Jetpack menu icon on WordPress 7.2 and later, so it sits better beside the new line icons, and center it vertically in the folded and mobile menus. [#55594]
- Connection: Let any connected administrator transfer connection ownership, not only the current owner. [#55900]
- Limit Stats abilities for AI agents to the last 30 days on sites without full Stats history. [#56143]
- My Jetpack: Compare free and paid Social features alongside Jetpack Pro when available. [#56157]
- Premium Analytics: Point the Visitor consent notice's Learn more link at the visitor consent setup guide. [#56063]
- Premium Analytics: Unlock UTM, device, and region and city stats for free sites connected after the new Stats pricing launches. [#56292]

### Fixed
- Connection: Improve the security of requests to WordPress.com. [#56328]
- Hide private and draft posts from Stats lists for users who cannot open them, and let editors see the stats of a post whose type is no longer registered. [#55924]
- Leave pages the user cannot open out of the pages a video was played on. [#55985]
- My Jetpack: Fix the Stats card's chart and metric cards for screen readers and keyboard users. [#56223]
- My Jetpack: Keep the "Popular upgrade" label white when other styles change paragraph colors. [#56154]
- My Jetpack: Show a banner about turning features on when no feature has an Overview card yet, for example to users who cannot view Stats. Show an error with a Reload button when features can't be loaded. [#56182]
- My Jetpack: Show consistent discount percentages and billing periods when comparing upgrade offers. [#56253]
- Premium Analytics: Open the report of a page from its Stats links, as the dashboard does. [#55899]
- Premium Analytics: Use DataViews' native title ellipsis and hide dual-CSS row fade gutters. [#56162]

## [2.0.0] - 2026-12-10
### Security
- Hide subscriber email addresses from users who can view Stats but are not administrators, and commenter email addresses from those who cannot moderate comments. [#55559]
- Limit subscriber data to subscriber counts, so users who can view Stats cannot read the subscriber list. [#55502]
- Only load a post's or video's stats, post details, and comments on password-protected posts for users who can open that post on the site. [#55668]

### Added
- Add a redesigned Jetpack Stats dashboard, replacing classic Stats: rebuilt Traffic and Insights tabs, customizable widget layouts and tab ordering on paid plans, bar/line charts with previous-period comparisons and period navigation, an interactive Locations map with city-level drill-down, full-list report pages with search, sorting, and CSV exports, and a dedicated Stats settings page. [#55286]
- Add WP Consent API support: respect visitor statistics consent choices (including on AMP pages with an AMP consent banner) and declare conformance in Site Health. [#54187]
- AI Agents: Make Stats abilities available to AI agents by default. Return false from the jetpack_wp_abilities_enabled filter in an mu-plugin to turn them off. [#53563]

### Changed
- General: Update minimum WordPress version to 7.1, tested up to 7.2. [#55960]
- Load the Stats dashboard faster by batching data requests, and switch between My Jetpack and Stats without a full page reload. [#55211]
- Stats widget: Show a skeleton while the wp-admin dashboard widget loads instead of a spinner. [#54257]
- Update package dependencies (including My Jetpack and WordPress.com connection improvements). [#53448]

### Removed
- Settings: Remove the WordPress.com Reader "Show post views for this site" setting, which no longer has any effect. [#54987]

### Fixed
- Fix a fatal error when activating Jetpack Stats alongside an older Jetpack plugin. [#54012]
- Show upgrade page prices in your local currency when a WordPress.com account is not connected, and stop showing free-plan paywalls on sites whose plan already includes those stats. [#55296]
- Show view counts in the Pages list, and any list with more than 100 posts, instead of leaving them blank. [#53045]

## 1.0.0 - 2026-09-23
### Added
- Initial release of Jetpack Stats as a standalone plugin.

[2.2.0-alpha]: https://github.com/Automattic/jetpack-stats-plugin/compare/2.1.0...2.2.0-alpha
[2.1.0]: https://github.com/Automattic/jetpack-stats-plugin/compare/2.0.0...2.1.0
[2.0.0]: https://github.com/Automattic/jetpack-stats-plugin/compare/1.0.0...2.0.0
