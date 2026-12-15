---
title: The Sites page
description: "The Plausible Sites page lists all your tracked websites with 24-hour visitor counts and trend graphs. Switch teams, search sites and add new properties from here."
---

import useBaseUrl from '@docusaurus/useBaseUrl';

When you log into your Plausible Analytics account, you are met with [the **Sites page**](https://plausible.io/sites), which lists all the websites you have access to.

<div class="browser screenshot-padded">
<img alt="Plausible Sites page for Your Team with the consolidated view, the site cards and the Most visitors sort menu" src={useBaseUrl('img/plausible-sites-list.webp')} width="1136" height="642" loading="lazy" decoding="async" />
</div>

In the top right, you can access your account settings, switch between teams or log out of your account. Further down the Sites page, you have the search box on the left so you can quickly find any site. And, the sort menu and the **Add website** button on the right so you can [add a new site](add-website.md) to your account.

The rest of the Sites page features all your sites. To give you a quick overview, we display the number of visitors in the last 24 hours next to each site. There's also a graph of each site for a quick overview of the traffic and a comparison to the previous 24 hour period so you can see the trend.

If you have multiple websites, there's also [the consolidated view](consolidated-views.md) which gives you an overview of traffic across all your websites. This allows you to quickly see the total number of visitors and other key metrics across all your properties in one place.

## Switch between teams

If you are a member of multiple teams, clicking on your profile picture in the top right lists all the teams you belong to. Selecting a team switches your context to that team's sites, settings and subscription. New sites you add go into the team you have selected. This makes it easy to manage separate client accounts or organizations from a single Plausible login.

## Your profile picture

We use [Gravatar](https://gravatar.com) to get your account profile picture that's displayed in the top right. Gravatar is a service that allows you to have the same picture as your avatar on many websites on the web.

If your personal avatar isn't displayed or you'd like to use a different picture, please add the email address associated with your Plausible account to your Gravatar account and choose the avatar you want to use.

We use a proxy for this request to ensure your information is not exposed to Gravatar. This method prevents the IP address, user agent and referrer header from being sent.

## Website settings

You can click on any website to enter [its stats dashboard](guided-tour.md) or you can hover over its card and click the **Site settings** icon (the gear) to enter the [website settings section](website-settings.md). That's where you can add team members, create custom events, set up funnels and more.

There are a couple of keyboard shortcuts that you can use on the Sites page. You can press `/` to start a search or press the `Esc` key to clear the search. For more shortcuts that you can use on the dashboard itself, take a look at [this list](keyboard-shortcuts.md).

## Pin your most-used sites for quick access

You can pin sites that you want to feature at the top of the Sites page. You can pin up to nine sites. The most recently pinned site will automatically appear at the top of your list, helping you organize your dashboards by how often you use them.

To pin a site, hover over its card and click the **Pin site** icon (the pin). To unpin a site, hover over it and click the filled pin icon, **Unpin site**. On touch screens, the pin and settings icons are always shown.

<div class="browser">
    <video autoPlay loop muted controls width="100%">
        <source src={useBaseUrl('/video/pin-site.mp4')} type="video/mp4" />
    </video>
</div>

## Sorting sites

To change the order of your sites, use the sort menu to the right of the search box. It shows the order you're using, which is **Most visitors** by default. Click it to choose another:

- **Most visitors** and **Fewest visitors** sort your sites by the number of visitors in the last 24 hours
- **Name A-Z** and **Name Z-A** sort your sites alphabetically by domain name

Your choice is saved, so the Sites page keeps the same order the next time you log in. Pinned sites stay at the top whichever order you choose.

## Access your pinned sites from the site switcher list

Your pinned sites will also show up in the site switcher list that you can see within each dashboard by clicking on the site name in the top left. You can navigate between the sites in the site switcher list using keyboard shortcuts 1 to 9.

<div class="browser screenshot-padded" style={{maxWidth: '400px'}}>
<img alt="Plausible site switcher with the pinned site plausible.io first and keyboard shortcuts" src={useBaseUrl('img/plausible-site-switcher-pinned-sites.webp')} width="352" height="213" loading="lazy" decoding="async" />
</div>
