---
title: Export your website stats
description: "Export your Plausible stats as CSV files directly from the dashboard. Filter by date range, audience segment or goal, including data imported from other tools."
---

import CtaBox from '@site/src/components/CtaBox';
import useBaseUrl from '@docusaurus/useBaseUrl';

Choose an export method based on what you need:

| Option | Best for |
|---|---|
| [Dashboard export](#export-specific-time-ranges-or-audience-segments) | Downloading CSV reports for a specific date range, audience segment or goal, including imported data. |
| [Site settings export](#export-all-stats-to-date) | Saving all native Plausible stats for a site. Excludes imported data. |
| [Stats API](#use-the-stats-api) | Querying aggregated stats programmatically for custom reports or integrations. |
| [Scheduled raw event data exports](#scheduled-raw-event-data-exports) | Receiving daily event-level data in your own storage for warehousing or custom analysis. |

<CtaBox
  headline="Own your website stats and export them as CSV. Try Plausible free for 30 days, no credit card required"
  link="https://plausible.io/register"
  linkText="Start free trial"
/>

:::note Exporting after your trial or subscription ends
If you no longer have an active trial or subscription, you can still export your stats from **Site Settings → Imports & exports** before your dashboards and stats are deleted. Dashboard exports and the Stats API are unavailable without an active trial or subscription.

Open your [Sites page](https://plausible.io/sites), hover over your website and click its **Site settings** icon (the gear), then follow the [Export all stats to date](#export-all-stats-to-date) instructions below. Request and download your export before deletion.
:::

## Export specific time ranges or audience segments

You can export your stats directly from your Plausible dashboard. This is the quickest and most convenient option when you want to export specific audience segments or time ranges for reporting purposes. It also allows you to export any of the data that you imported into Plausible from external sources such as Google Analytics. Here's how to do it:

1. Select the date range in the top right of your Plausible dashboard to view the specific time period
2. [Filter your dashboard](filters-segments.md) by any metric that you wish to create a specific audience segment. Do include a goal in the filter (such as external link clicks, file downloads or custom events) if you're looking to export specific conversion metrics
3. If applicable, open the options menu (the **⋮** icon in the top bar, to the right of the date picker) and toggle **Include imported data** to choose whether you want your imported data to be included in the export
4. Then open the options menu and click **Export stats** to download the stats for your chosen view and segment

<div class="browser screenshot-padded">
<img alt="Plausible dashboard options menu with the Export stats button" src={useBaseUrl('img/plausible-export-dashboard-stats.webp')} width="1088" height="531" loading="lazy" decoding="async" />
</div>

### What the dashboard export contains

The ZIP file holds one CSV file per dashboard report: visitors, pages, entry pages, exit pages, channels, sources, referrers, UTM tags, countries, regions, cities, browsers, operating systems, devices, custom properties and conversions. All of them follow the date range and filters you selected.

The visitors file follows the interval of your top chart, such as one row per day. The other files hold totals for the whole date range, with one row per page, source and so on. To keep the export quick, each of these files has the top 300 entries, and the pages and exit pages files have the top 100. For a full data export, refer to the instructions below.

:::tip
If you exported data for outbound link clicks, file downloads or 404 errors and want details like URLs, visitors, events and conversion rates, check the "custom_props.csv" file. The "conversions.csv" file only shows summary data.
:::

You can open these CSV files in Excel or other data analysis tools.

## Export all stats to date

Here's how to export all the native data collected for a particular Plausible dashboard to date. This export method is slower, cannot be segmented and is best suited for data portability purposes. It also doesn't include any data that you imported from external sources.

1. On your [Sites page](https://plausible.io/sites), hover over the website you'd like to export and click its **Site settings** icon (the gear). This opens its [site settings](website-settings.md), even if its dashboard is locked
2. In the **Imports & exports** section, find the **Export data** panel and click **Prepare download**
3. Your export will be queued and we'll email you when it's ready for download. The email says how long the download link stays valid

### What the export contains

The ZIP file holds one CSV file per report: visitors, sources, pages, entry pages, exit pages, locations, devices, browsers, operating systems, custom events and custom properties. Each file has one row per day for each item, such as one row per page per day with the full page path, so you get a complete list of every page that was visited. Visitors are counted per day, so adding them up across days gives a higher number than your dashboard shows for that period. Pageviews and visits can be added up. Scroll depth and time on page are stored as totals with their own visits columns: for a page's average over a period, add up `total_scroll_depth` and divide it by the sum of `total_scroll_depth_visits`. The same goes for `total_time_on_page` (in seconds) and `total_time_on_page_visits`. The files use the same format as our [CSV import](csv-import.md), so you can import them into another Plausible site.

## Use the stats API

As an alternative to exporting as CSV files or if you prefer a programmatic way to access your stats, please take a look at our [stats API](stats-api.md).

## Scheduled raw event data exports

If you need event-level data rather than aggregated stats, Plausible offers scheduled raw event data exports as part of our [Enterprise plans](https://plausible.io/enterprise-web-analytics). These cover advanced use cases such as data warehousing, internal analytics and compliance reporting.

Exports are delivered daily to your S3-compatible object storage. See the full guide for example Parquet files, supported formats and the policy on historical backfills.

[See full details, use cases and how to get started →](raw-data-export.md)
