---
displayed_sidebar: someSidebar
title: Hashed page paths
description: "Using hash-based URLs on your site? Enable hashed page path tracking in Plausible with a one-line config change to track each view as a separate page."
---

import useBaseUrl from '@docusaurus/useBaseUrl';

If your site is using page paths with a `#` in the URL, you can use our **Hashed page paths** tracking to see the different pages your visitors have viewed. Here's how to enable it:

## Update your snippet

We display your snippet during the process of adding a new site to your account. You can also find it in your [site settings](website-settings.md): in the **General** section, click **Review** next to **Site installation** in the **Tracking** area.

Update the snippet to pass the following argument to `plausible.init`:

```javascript
plausible.init({
  hashBasedRouting: true
})
```

Using the [NPM package](npm-package.md)? Pass `hashBasedRouting: true` to `init` in your code.

Your Plausible tracking snippet should be inserted into [the Header (`<head>`) section of your site](plausible-script.md). Place the tracking script within the `<head> … </head>` tags.

After you change the tracking snippet on your site, all the hash-based page paths will start being tracked and will be displayed in the **Top Pages** tab of your Plausible Analytics dashboard.
