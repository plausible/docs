---
title: File downloads tracking
description: "See which files visitors download and from which pages. Plausible automatically detects common file extensions. Enable it without writing custom code."
---

import useBaseUrl from '@docusaurus/useBaseUrl';

<div class="browser screenshot-padded">
<img alt="Plausible dashboard filtered to the File Download goal, with the File downloads tab listing downloaded file URLs" src={useBaseUrl('img/plausible-file-downloads-dashboard.webp')} width="1104" height="498" loading="lazy" decoding="async" />
</div>

:::note
If you use the file downloads tracking feature, then these count towards your billable monthly pageviews.
:::

File downloads tracking is essential for many site owners and Plausible helps you automate this process. Plausible can capture a file download event each time a link is clicked and that link contains a file extension. All the most common file extensions are tracked by default but you can also specify a custom list of file types to track. With our **File downloads** tracking you can:

* See which files are clicked the most
* See on which of your pages the particular file gets the clicks
* Filter the dashboard by a file URL to see what type of visitors click the most (referral source, entry page, location, device, browser, OS)
* Group your file downloads by any domain name or keyword

**File downloads** is an [optional enhanced measurement](script-extensions.md). If you want to track file downloads, here's how to enable it:

## Enable "File downloads" for your site

By default, **File downloads** is enabled when adding a new site to your Plausible account. You can enable or disable it by going to the **General** section of your [site settings](website-settings.md). In the **Tracking** area, use the **File downloads** toggle under **Default tracking**. Your changes take effect automatically without needing to update the snippet on your site.

<div class="browser screenshot-padded">
<img alt="Plausible site settings with File downloads switched on under Default tracking" src={useBaseUrl('img/plausible-file-downloads-setting.webp')} width="1104" height="711" loading="lazy" decoding="async" />
</div>

After you enable file downloads tracking on your site, all the file downloads will start being tracked and will be displayed in the **Goals** tab of your Plausible Analytics dashboard. You'll see the **File Download** goal as soon as the first file download has been tracked.

Heads up: File download tracking only works for clicks that happen on your tracked pages. If you share a direct link to a file in an email or elsewhere, those opens won't be counted. Visitors need to arrive at your site first and click the link from there.

:::note Using the NPM package?
The NPM package doesn't read your site settings. Set `fileDownloads: true` in `init` instead. [More details](npm-package.md#enable-optional-measurements-in-your-code).
:::

## See all the file download clicks in your dashboard

Click on **File Download** goal in the **Goals** tab of your Plausible dashboard to see the full list of all clicks on all files and have your dashboard filtered by file download clicks only. You can see:

* The number of total file download clicks (the **Events** column), including repeat clicks by the same visitor
* The number of unique file download clicks (the **Visitors** column), counting each visitor once
* The conversion rate
* Top referral sources that lead to clicks
* Top pages that drive the clicks
* Countries, regions and cities that click on file download
* Devices (screen size, browser, OS) that click on file download

Click on a particular file URL to filter the dashboard by those clicks only and get the full overview of that specific file.

Want to group file downloads by the domain name or any other keyword? In the **Filter** button in the top right of your dashboard, choose **Property**. Then select **url** (this includes all the file download URLs we have recorded), click the operator in the filter pill and choose "contains". Type whatever domain or keyword you want to group the file downloads by, select it and click **Done**.

## Which file types are tracked?

:::note
Automatic file download tracking only works for files hosted on the same domain as the tracked site. Files served from a CDN, another domain, or an untracked subdomain will be tracked as [outbound link clicks](https://plausible.io/docs/outbound-link-click-tracking) instead.
:::

Our **File downloads** tracking captures a file download event each time a link is clicked with a document, presentation, text file, compressed file, video, audio or other common file type. Both internal and external files downloads are tracked. These file extensions are tracked by default:

`.pdf`, `.xlsx`, `.docx`, `.txt`, `.rtf`, `.csv`, `.exe`, `.key`, `.pps`, `.ppt`, `.pptx`, `.7z`, `.pkg`, `.rar`, `.gz`, `.zip`, `.avi`, `.mov`, `.mp4`, `.mpeg`, `.wmv`, `.midi`, `.mp3`, `.wav`, `.wma`, `.dmg`

Note that clicks on download links within `svg` elements are not tracked.

A link is detected as a file download by the file extension at the end of its path, such as `/files/report.pdf`. Some CMSs serve files from addresses without an extension, such as `/web/content/1234`, so clicks on those links aren't detected. To track them, [add a CSS class name](custom-event-goals.md#add-a-css-class-name-to-the-element-you-want-to-track-on-your-site) to the link and track it as a custom event.

## What if I want to track a different file type?

You can also specify a custom list of file types to track with a `file-types` attribute tag. With this, you can track other file types not present in our default list. Say you only want to track `.js` and `.py` files, you can pass the following argument to `plausible.init`:

```javascript
plausible.init({
  fileDownloads: {
    fileExtensions: ["pdf", "js"]
  }
})
```

Using the `fileExtensions` option will override our default list and only your custom file type downloads will be tracked.

Learn more about [effectively optimizing for file downloads](https://plausible.io/blog/track-file-downloads-in-web-analytics) on our blog.

## Other automated goals

Plausible also offers automated tracking for [outbound link clicks](outbound-link-click-tracking.md) and [form submissions](form-submissions-tracking.md). These can be enabled under **Default tracking** in the **Tracking** area of your site settings without any code changes. You can also track [404 error pages](error-pages-tracking-404.md) with a small snippet of code.

## How to disable "File downloads" tracking for your site

Go to the **General** section of your [site settings](website-settings.md). In the **Tracking** area, switch off **File downloads** under **Default tracking**. Your changes take effect automatically without needing to update the snippet on your site.

After you disable file downloads tracking, we will automatically remove the goal called `File Download` from your site.
