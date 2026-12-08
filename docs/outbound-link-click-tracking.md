---
title: Outbound link tracking
description: "See which external links visitors click and which pages drive those clicks. Enable outbound link tracking in Plausible without writing any custom code."
---

import useBaseUrl from '@docusaurus/useBaseUrl';

<div class="browser">
<img alt="Outbound link click tracking" src={useBaseUrl('img/outbound-link-click-tracking.png')} />
</div>

:::note
If you use the outbound link click tracking feature, then these count towards your billable monthly pageviews.
:::

Outbound link click tracking is essential for many site owners and Plausible helps you automate this process. With our **Outbound links** tracking you can:

* See which external URLs are clicked the most
* See on which of your pages the particular outbound link gets the clicks
* Filter the dashboard by external URL to see what type of visitors click the most (referral source, entry page, location, device, browser, OS)
* Group your external link clicks by domain name or any keyword

**Outbound links** is an [optional enhanced measurement](script-extensions.md). If you want to track external link clicks, here's how to enable it:

## Enable "Outbound links" for your site

By default, **Outbound links** is enabled when adding a new site to your Plausible account. You can enable or disable it by going to the **General** section of your [site settings](website-settings.md). In the **Tracking** area, use the **Outbound links** toggle under **Default tracking**. Your changes take effect automatically without needing to update the snippet on your site.

<div class="browser screenshot-padded">
<img alt="Plausible site settings with Outbound links switched on under Default tracking" src={useBaseUrl('img/plausible-outbound-links-setting.webp')} width="1144" height="727" loading="lazy" decoding="async" />
</div>

After you enable outbound link click tracking, we will automatically add a new goal called `Outbound Link: Click` to your site.

:::note Using the NPM package?
The NPM package doesn't read your site settings. Set `outboundLinks: true` in `init` instead. [More details](npm-package.md#enable-optional-measurements-in-your-code).
:::

## See all the outbound link clicks in your dashboard

Click on **Outbound Link: Click** goal in the **Goals** tab of your Plausible dashboard to see the full list of all clicks on all external links and have your dashboard filtered by external clicks only. You can see:

* The number of total external link clicks (the **Events** column), including repeat clicks by the same visitor
* The number of unique external link clicks (the **Visitors** column), counting each visitor once
* The conversion rate
* Top referral sources that lead to clicks
* Top pages that drive the clicks
* Countries that click on external links
* Devices (screen size, browser, OS) that click on external links

Click on a particular external URL to filter the dashboard by those clicks only and get the full overview of that specific URL.

Want to group external link clicks by the domain name or any other keyword? In the **Filter** button in the top right of your dashboard, choose **Property**. Then select **url** (this includes all the external link click URLs we have recorded), click the operator in the filter pill and choose "contains". Type whatever domain or keyword you want to group the external link clicks by, select it and click **Done**.

:::tip Are you using cloaked affiliate links on your site?
Here's how to automatically [track clicks on cloaked affiliate links](custom-automatic-link-tracking.md)
:::

Check out this blog post for more details on the value of [tracking outbound link clicks](https://plausible.io/blog/track-outbound-link-clicks).

## Leave out clicks to your own subdomains

A link counts as outbound when it leads to a different hostname. That includes your own subdomains: a click from `www.yoursite.com` to `shop.yoursite.com` is recorded as an outbound link click.

To leave those clicks out, add a `transformRequest` option to the `plausible.init` call in your snippet. Replace `yoursite.com` with your own domain:

```javascript
plausible.init({
  // ... Other initialization options
  transformRequest: function (payload) {
    if (payload.n === 'Outbound Link: Click' && payload.p && payload.p.url) {
      var host = new URL(payload.p.url).hostname
      if (host === 'yoursite.com' || host.endsWith('.yoursite.com')) {
        return null
      }
    }
    return payload
  }
})
```

Returning `null` drops the event before it's sent. Clicks to all other sites are recorded as before. Clicks that were already recorded stay in your stats: to leave them out of your reports, filter by the **url** property with "does not contain" and your domain.

## Other automated goals

Plausible also offers automated tracking for [file downloads](file-downloads-tracking.md) and [form submissions](form-submissions-tracking.md). These can be enabled under **Default tracking** in the **Tracking** area of your site settings without any code changes. You can also track [404 error pages](error-pages-tracking-404.md) with a small snippet of code.

## How to disable "Outbound links" tracking for your site

Go to the **General** section of your [site settings](website-settings.md). In the **Tracking** area, switch off **Outbound links** under **Default tracking**. Your changes take effect automatically without needing to update the snippet on your site.

After you disable outbound link click tracking, we will automatically remove the goal called `Outbound Link: Click` from your site.
