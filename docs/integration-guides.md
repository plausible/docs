---
title: "Integration guides: WordPress, Shopify, Next.js and more"
sidebar_label: Integration guides
description: "Install Plausible Analytics on WordPress, Shopify, Webflow, Squarespace, Ghost, Next.js and more. Find the setup guide or plugin for your platform."
---

import CtaBox from '@site/src/components/CtaBox';

<span id="official-integrations" />
<span id="add-the-snippet-to-the-header-of-your-site" />

For most websites, paste [your Plausible snippet](plausible-script.md) into the `<head>` of each page or your shared layout. If you use a website builder, CMS or JavaScript framework, find your platform below for the exact steps.

**Common ways to install Plausible**

- **WordPress or WooCommerce?** Install our [WordPress plugin](wordpress-integration.md).
- **Already using Google Tag Manager?** Add our [GTM template](google-tag-manager-integration.md).
- **Want to bundle the tracker with your app?** Use our [NPM package](npm-package.md).
- **Sending events from a server or mobile app?** Use the [Events API](events-api.md).

<CtaBox
  headline="Don't have a Plausible account yet? Create one first, then follow the guide for your platform"
  link="https://plausible.io/register"
  linkText="Create free account"
/>

<span id="community-contributed-integrations" />

## Website builders and CMS platforms

| Platform | How it works |
| --- | --- |
| [Bubble.io](https://bubble.io/plugin/plausible-1676637257786x508745208583421950) | Plugin to integrate Plausible into Bubble |
| [Buttondown](buttondown.md) | Track newsletter archive visits, outbound clicks and signups |
| [Carrd](carrd-integration.md) | Add the snippet with an Embed component |
| [Craft CMS](https://plugins.craftcms.com/plausible) | Dashboard widgets to display analytics data from Plausible |
| [DatoCMS](https://www.datocms.com/marketplace/plugins/i/datocms-plugin-plausible) | Provides a link to Plausible for the current record on the sidebar |
| [Discourse](discourse-integration.md) | Add the snippet to a theme component |
| [Drupal](https://www.drupal.org/project/plausible_tracking) | Use the Plausible Tracking module for custom events and downloads, or the [Plausible module](https://www.drupal.org/project/plausible) to exclude pages and user roles |
| [Flipsite](https://flipsite.io/blog/plausible-analytics/) | Enable Plausible in your Flipsite settings |
| <span id="framer" />[Framer](framer-integration.md) | Add the snippet in your project’s Custom Code settings |
| [Ghost](ghost-integration.md) | Paste the snippet into the site header using Code Injection |
| [Grav](https://github.com/iainsgillis/grav-plugin-plausible) | Add Plausible Analytics to your Grav CMS site and configure it from the admin panel |
| [HubSpot](hubspot-analytics.md) | Paste the snippet into the Site header HTML field |
| [Hugo](hugo-integration.md) | Install the community-maintained Hugo plugin or follow the manual setup |
| [Kirby](https://github.com/rowdyrabouw/kirby3-plausible) | Frontend snippet and Kirby panel |
| [Magento / Adobe Commerce](https://github.com/Pixel-Open/magento-plausible) | Save visited pages, access analytics in admin area, manage goals and more |
| [MediaWiki](https://github.com/octfx/mediawiki-extension-Plausible) | MediaWiki extension to enable Plausible Analytics |
| [Micro.blog](https://github.com/LukasRos/plugin-plausible) | Integrate Micro.blog with Plausible Analytics. Add under "Find Plug-ins" in Micro.blog |
| [Neos CMS](https://github.com/CarbonPackages/Carbon.Plausible) | Add Plausible Analytics to your Neos site |
| [Notion](https://super.so/) | Use a service like Potion or Super (paid tools) to add custom code to your Notion website |
| [Odoo](odoo-integration.md) | Connect your Odoo website to Plausible Cloud |
| [Open Journal Systems (OJS)](https://gitlab.com/ubiquitypress/ojs-plugin-site-usage) | Displays the Plausible dashboard in the editor dashboard for journal editors and managers |
| [PayloadCMS](https://nouance.io/articles/announcing-the-dashboard-analytics-plugin) | Add charts and statistics widgets directly in your admin interface |
| [Pika](https://pika.page/) | Add the snippet to your site using custom code on the Pro plan |
| [Podcastpage.io](https://podcastpage.io/) | Enable the Plausible script through the "Integrations" page of your dashboard |
| [Prestashop](https://pixel-open.org/projects/prestashop-plausible/) | Add Plausible in Prestashop |
| [Publii](https://marketplace.getpublii.com/plugins/plausible-analytics/) | Plausible plugin for Publii |
| [Readymag](https://help.readymag.com/hc/en-us/articles/26933451909019-Plausible) | How to add the script to your Readymag website |
| [Sanity.io](https://www.sanity.io/plugins/plausible-iframe) | Show Plausible as an iframe inside of the Sanity dashboard |
| <span id="shopify" />[Shopify](shopify-integration.md) | Add the snippet to your theme for storefront traffic and a custom pixel for checkout and purchase revenue |
| [Shopware](https://store.shopware.com/en/campi10096862362m/plausible-tracking-and-ecommerce-cloud.html) | Add Plausible Analytics to Shopware 6 with custom events and ecommerce data |
| [Squarespace](squarespace-integration.md) | Add the snippet to your site header using Code Injection |
| [Statamic](https://statamic.com/addons/jack-whiting/plausible) | A wrapper around the Plausible API that fetches analytics into your dashboard |
| [Sylius](https://github.com/Setono/sylius-plausible-plugin) | Integrates Plausible seamlessly into your Sylius store |
| [TYPO3](https://extensions.typo3.org/extension/plausibleio) | TYPO3 extension for Plausible |
| [Webflow](webflow-integration.md) | Paste the snippet in Site settings under Custom code |
| [Wix](wix-integration.md) | Add the snippet to all pages using Custom Code |
| <span id="wordpress-plugin" />[WordPress](wordpress-integration.md) | Install our WordPress plugin to track visits, view your dashboard in WordPress and measure WooCommerce revenue |

<span id="javascript-frameworks-and-frontend-libraries" />

## JavaScript frameworks

<span id="npm-package" />

The snippet picks up changes from your Plausible site settings. Use our [NPM package](npm-package.md) if you want to bundle the tracker with your app or [pin its version](npm-package.md#pin-a-version-and-review-updates).

| Framework | How it works |
| --- | --- |
| [Astro](astro-integration.md) | Add Plausible to your base layout, including sites that use the ClientRouter |
| [Gatsby](https://www.gatsbyjs.com/plugins/gatsby-plugin-plausible/) | A Gatsby plugin for adding Plausible Analytics to your Gatsby site |
| [Gridsome](https://github.com/svendroid/gridsome-plugin-plausible-analytics) | A plugin to add Plausible Analytics to your Gridsome site |
| [Hexo](https://github.com/maaaaarco/hexo-plausible-analytics) | A simple Hexo plugin to inject Plausible script into your pages |
| [Next.js](nextjs-integration.md) | Follow the App Router guide for the snippet, NPM package and proxy options. The community package [next-plausible](https://github.com/4lejandrito/next-plausible) also supports proxying |
| [Nuxt](https://nuxt.com/modules/plausible) | Nuxt module to natively integrate Plausible Analytics |
| [React](react-integration.md) | Add Plausible to a client-side React app, for example one built with Vite |
| [React Router](react-router-integration.md) | Add Plausible to React Router v7 in framework mode or library mode |
| [TanStack Start](tanstack-start-integration.md) | Add Plausible to your root route or initialize the NPM package on the client |
| Vue.js | Use [vue-plausible](https://github.com/moritzsternemann/vue-plausible) for Vue or Nuxt, or [v-plausible](https://github.com/productdevbookcom/v-plausible) for Vue 3 or Nuxt 3 |
| [VuePress](https://github.com/spekulatius/vuepress-plugin-plausible) | A VuePress-plugin for Plausible on your documentation website |

Plausible automatically tracks [page changes in single-page apps](spa-support.md) that use `pushState`. For other routing setups, see [hash-based routing](hash-based-routing.md) or [manual pageviews for Turbo](script-extensions.md#manual-pageviews).

## Other ways to install Plausible

### Google Tag Manager template

Install our [Google Tag Manager template](google-tag-manager-integration.md) to track pageviews and custom events from GTM. You can reuse events you already send to GA4.

### Documentation tools

| Platform | How it works |
| --- | --- |
| [Doctave](https://docs.doctave.com/docs/integrations/plausible) | How to add Plausible to your Doctave project |
| [Docusaurus](docusaurus-integration.md) | How to add the script to your Docusaurus site |
| [GitBook](https://www.gitbook.com/integrations/plausible) | Track traffic in your published spaces from your Plausible dashboard |
| [HelpDocs](https://support.helpdocs.io/article/63zwj1o9vy-connecting-plausible-analytics) | Native Plausible integration for your knowledge base |
| [MkDocs](https://material-plausible-plugin.ale.sh/) | Plausible Analytics support in Material for MkDocs |
| [Sphinx / Read The Docs](https://pypi.org/project/sphinx-plausible/) | Plausible Sphinx extension |
| [TypeDoc](https://typedoc-plausible.ale.sh/) | TypeDoc Plausible plugin for your built HTML docs |

<span id="server-side-tracking-and-mobile-apps-tracking" />

### Backend frameworks and server-side libraries

Use the [Events API](events-api.md) to send pageviews and events from your server. The community libraries below cover tracking, proxying and querying stats.

| Library | How it works |
| --- | --- |
| [Bridgetown](https://rubygems.org/gems/bridgetown-plausible) | Provides the plausible Liquid tag & ERB helper to your Bridgetown site |
| [Django-Plausible](https://pypi.org/project/django-plausible/) | Django module for easy Plausible integration, with Wagtail support |
| [Django-plausible-proxy](https://github.com/imankulov/django-plausible-proxy) | Module to proxy requests and send server-side events to Plausible Analytics |
| [Elixir](https://hex.pm/packages/plausible) | Elixir library to push events to Plausible |
| [Go](https://github.com/andrerfcsantos/go-plausible) | Golang wrapper for the Plausible API |
| [Jekyll](https://github.com/hendrikschneider/jekyll-analytics) | Web analytics for Jekyll. Install the plugin, configure it and you're done |
| [Laravel Plausible](https://github.com/VincentBean/laravel-plausible) | Blade view with the script tag for Plausible and a wrapper for custom events |
| [Laravel Plausible API](https://github.com/njoguamos/laravel-plausible) | A Laravel package for interacting with the Plausible API |
| [Laravel Plausible Exclude](https://github.com/swiftmade/laravel-plausible-exclude) | Quickly add a page to exclude your visits from Plausible |
| [R](https://github.com/giocomai/plausibler) | R wrapper for the Plausible API |
| [Ruby](https://github.com/dailytics/plausible_api) | Simple wrapper to read the Plausible API with Ruby |
| [Ruby on Rails Proxy](https://github.com/appercept/plausible_proxy_rails) | Plausible Analytics proxy for Ruby on Rails |

### Mobile and native app SDKs

Use the [Events API](events-api.md#tracking-mobile-apps) to track screen views in a native app, or choose a community SDK below. For Cordova, Capacitor and other hybrid apps, see [tracking on localhost](script-extensions.md).

| Platform | How it works |
| --- | --- |
| [Android SDK](https://github.com/wbrawner/plausible-android) | An Android SDK for Plausible Analytics |
| [Flutter](https://pub.dev/packages/plausible_analytics) | Send pageviews and custom events to Plausible |
| [Qt6 / QML](https://gitlab.com/kelteseth/qml-plausible) | Qt6 QML plugin for Plausible |
| Swift | Track pageviews and events with [PlausibleSwift](https://github.com/nickoneill/PlausibleSwift) or [AviaryInsights](https://github.com/brightdigit/AviaryInsights) |

### Special configurations

<span id="run-plausible-as-a-first-party-connection" />

To serve the tracker and send events through your own domain, follow our [proxy guide](proxy/introduction.md).

| Setup | How it works |
| --- | --- |
| [DNT and offline](https://github.com/ian/analytics/tree/main/packages/plausible) | Add Do Not Track and offline functionality via the analytics library |
| [Google AMP pages](amp-pages.md) | Add an `amp-analytics` block to your AMP pages to track them with Plausible |
| [Google Chrome extensions](https://gist.github.com/Joelkw/31b798f69c714c00e9e097b1fd4bb3c8) | Instructions for tracking Chrome browser extensions with Plausible |
| [Segment](https://www.twilio.com/docs/segment/connections/destinations/catalog/google-tag-manager) | Connect Segment through our [Google Tag Manager template](google-tag-manager-integration.md) |
| [Stripe, Paddle, Lemon Squeezy and Polar](ecommerce-revenue-tracking.md#track-payments-from-stripe-paddle-lemon-squeezy-and-polar) | Send revenue from hosted and overlay checkouts to Plausible |

<span id="data-pipelines-warehouses-and-other-ways-of-viewing-plausible-stats-elsewhere" />

## Use your Plausible data elsewhere

<span id="data-studio-connector" />

See [Accessing your Plausible data](data-access.md) for the [Stats API](stats-api.md), [MCP server](mcp.md), exports and [warehouse connectors](data-pipelines.md). To build client reports, use our [Looker Studio connector](https://plausible.io/looker-studio-connector) on the [Business plan](subscription-plans.md). Follow the [connector setup guide](looker-studio.md) to get started.

### Monitoring and automation

| Tool | How it works |
| --- | --- |
| [Grafana](https://github.com/netservicedev/grafana-plausible-dashboard) | Observe Plausible records from Prometheus in Grafana |
| [n8n](https://www.npmjs.com/package/n8n-nodes-plausible) | Community node for working with the Plausible API |
| [Prometheus](https://github.com/riesinger/plausible-exporter) | Add Plausible records to Prometheus with the Plausible exporter |

Let us know if you’ve built an integration you’d like us to include.
