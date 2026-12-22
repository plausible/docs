---
displayed_sidebar: someSidebar
title: Adding Plausible to Ghost
sidebar_label: Ghost
description: "Add Plausible Analytics to Ghost using code injection. Tracks your entire site with one snippet. No cookies, no personal data collected."
---

import CtaBox from '@site/src/components/CtaBox';
import useBaseUrl from '@docusaurus/useBaseUrl';

You can use the **[Ghost code injection](https://ghost.org/integrations/plausible/)** feature to add Plausible Analytics tracking code to your Ghost website same way you would add Google Analytics code or any other JavaScript code. 

In Ghost you can inject code across your entire site or on an individual post or page. Since Plausible needs to track analytics across your entire site, use the global code injection feature which can be found in the Ghost Admin settings menu.

<CtaBox
  headline="Privacy-first analytics for your Ghost publication"
  link="https://plausible.io/register"
  linkText="Start free trial"
/>

* In Ghost Admin, open **Settings → Advanced → Code Injection**. You can also follow [Ghost's current code injection guide](https://ghost.org/help/code-injection-styles/).

* Paste your [Plausible tracking snippet](plausible-script.md) to the **Site Header** text box. Code added into the **Site Header** field is injected into the `<head>` tag on every page of your site.

* After adding your code, click on the **Save** button.

Now you can go to your website and verify whether Plausible Analytics script has been added and to your Plausible Analytics account to see whether the stats are being tracked. See here [how to verify the integration](troubleshoot-integration.md).

<div class="browser">
<img alt="Ghost Portal flows" src={useBaseUrl('img/portal-ghost.webp')} width="1459" height="971" loading="lazy" decoding="async" />
</div>

The Sign In/Sign up flows are part of Ghost's [Portal](https://ghost.org/help/setting-up-portal/) app and it's an unified experience for all Ghost sites. You cannot customize these flows by adding an ID or CSS class.

However, you can bypass this and customize your sign up flows by using a custom theme on the "[Publisher plan](https://ghost.org/pricing/)" or higher. 

If you're using a custom theme, you can keep your Plausible tracking snippet installed and add the event CSS class to the element that you want to track as explained in [this doc](https://plausible.io/docs/custom-event-goals).

## What's next?

- [Verify the integration](troubleshoot-integration.md) to confirm the snippet is firing and stats are being collected
- [Set up a pageview goal](pageview-goals.md) for your newsletter signup confirmation page to track how many visitors become subscribers
- [Invite your team](users-roles.md) or [create a shared link](shared-links.md) for collaborators who need read access to your stats
