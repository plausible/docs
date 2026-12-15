---
displayed_sidebar: someSidebar
title: Adding Plausible to Framer
sidebar_label: Framer
description: "Add Plausible Analytics to your Framer site by pasting the snippet into Custom Code in your site settings. Privacy-first, cookie-free tracking."
---

import CtaBox from '@site/src/components/CtaBox';

Here's how to add Plausible Analytics to your Framer site.

<CtaBox
  headline="Add privacy-first analytics to your Framer site"
  link="https://plausible.io/register"
  linkText="Start free trial"
  platform="Framer"
/>

## How to add Plausible to your Framer website

1. In Framer, open **Project Settings** and select **Custom Code**. Click **Add Script** (or **+** if you already have scripts).
2. Name the script **Plausible** and paste the full snippet from **General → Site installation → Review** in your [Plausible site settings](website-settings.md).
3. Place it at the end of the `<head>`, apply it to all pages and choose **Once**. Plausible tracks page changes automatically.
4. Save the script and publish your site.

Framer runs custom code on the published site. You can find more detail in [Framer’s custom code guide](https://www.framer.com/help/articles/how-to-add-custom-code/).

## Verify your installation

Open your published site and follow an internal link to a second page. In the [realtime dashboard](realtime-dashboard.md), look for both paths under **Top Pages**. If a page is missing, [check your installation](troubleshoot-integration.md).

## What's next?

- [Create goals](custom-event-goals.md) in your Plausible site settings to track custom events such as button clicks
- [Set up a pageview goal](pageview-goals.md) for your "thank you" page to track form submissions
- [Build a funnel](funnel-analysis.md) to see where visitors drop off
