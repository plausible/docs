---
displayed_sidebar: someSidebar
title: Adding Plausible to WordPress
sidebar_label: WordPress
description: "Install and configure the official Plausible WordPress plugin: token setup, enhanced measurements, ecommerce revenue, proxy and viewing stats inside WordPress."
---

import useBaseUrl from '@docusaurus/useBaseUrl';
import CtaBox from '@site/src/components/CtaBox';

The best way to add Plausible to your WordPress site is our official plugin. It gives you a Plausible configuration page directly in your WordPress dashboard, with one-click options for goal tracking, ecommerce revenue, the proxy and more. No code required.

This page covers everything the plugin can do. If you only want a quick start, the first two sections (install and connect) are all you need.

<CtaBox
  headline="Get privacy-friendly analytics for your WordPress site with our official plugin. Try Plausible free for 30 days, no credit card required."
  link="https://plausible.io/register"
  linkText="Start free trial"
  platform="WordPress"
/>

## Install the plugin

You need a Plausible account before the plugin can send data. [Register your account](register-account.md) and [add your website](add-website.md) first. Enter your domain without `https` or `www`, so `https://www.yourdomain.com` becomes `yourdomain.com`.

Then install the plugin from your WordPress dashboard:

1. Go to the **Plugins** section in the left-hand navigation.
2. Click **Add Plugin** and search for "Plausible Analytics".
3. Open the official listing, then **Install** and **Activate**.

You can also install it from the [official plugin directory](https://wordpress.org/plugins/plausible-analytics/). After activation, the plugin walks you through a Get Started guide. Every option there is also available later in the plugin settings screen, described below.

The plugin tracks the pages WordPress itself serves. A standalone HTML file uploaded to your media library (`wp-content/uploads`) is served outside your theme, so it needs the snippet pasted into its own `<head>`: to find the snippet, open the **General** section of your [site settings](website-settings.md) and click **Review** next to **Site installation** in the **Tracking** area.

<div class="browser">
  <img alt="Activate the Plausible Analytics WordPress plugin" src={useBaseUrl('img/activate-our-wordpress-plugin.png')} />
</div>

## Connect with a plugin token

In the **Domain Name** field, enter your domain exactly as added to your Plausible account (no `https` or `www`).

To manage everything from WordPress without visiting your Plausible account, generate a plugin token:

1. Click the token link in the plugin settings. It takes you to plausible.io.
2. Enter a description such as `WordPress`, if it isn't already filled in, and click **Create plugin token**.
3. Copy the token displayed on the next screen. It won't be shown again after you close the modal.
4. Back in the plugin, paste it into the **Plugin Token** field and click **Connect**.

If clicking the link in step 1 does nothing, see [token link doesn't do anything](#token-link-doesnt-do-anything) to create the token manually.

<div class="browser screenshot-padded" style={{maxWidth: '480px'}}>
  <img alt="Create a Plausible plugin token for WordPress: enter WordPress as the description, then click Create plugin token" src={useBaseUrl('img/plausible-create-wordpress-plugin-token.webp')} width="896" height="548" loading="lazy" decoding="async" />
</div>

Your site is now being tracked. You can confirm tracking from your [site settings](website-settings.md) at any time.

:::note Seeing an "invalid token" error?
Plugin tokens are site-specific and always start with `plausible-plugin-`. Make sure the token was created for the exact site you are connecting, and generate a new one if in doubt.
:::

Your plugin tokens for a site are listed under **Site Settings** > **Integrations** > **Plugin tokens**, with when each was last used. To revoke one, click the delete icon next to it. Creating a new token doesn't revoke the older ones, so revoke any you no longer use.

## WordPress multisite networks

You can track a WordPress multisite network in one Plausible dashboard. Install the plugin once through **Network Admin → Plugins**, then either **Network Activate** it or activate it individually on the sites you want to track.

To send traffic from those sites to one dashboard:

1. [Add your network's main domain](add-website.md) as a site in Plausible, for example `example.com`.
2. Open the Plausible plugin settings in each WordPress site's dashboard.
3. Enter the same main domain in **Domain Name** on every site, exactly as added to Plausible. For example, use `example.com` for both `blog.example.com` and `example.com/shop/`.
4. [Connect each site with a plugin token](#connect-with-a-plugin-token) created for that same Plausible site.
5. Visit each site while logged out of WordPress and check that its traffic appears in your Plausible dashboard.

Network activation makes the plugin active across the network, but does not copy its connection settings to each site. Connecting only the main WordPress site is not enough. Configure each site you want included, including any sites you add later.

The shared dashboard combines traffic from all configured sites. For subdomains or mapped domains, [filter by hostname](subdomain-hostname-filter.md#filtering-traffic-by-hostname) to see one site's traffic. For subdirectory sites, [filter by page path](pageview-goals.md#how-to-group-your-pages). Pages with the same path on different hostnames are grouped by default; [break the Pages report down by URL](top-pages.md#break-down-by-full-url) to tell them apart.

One shared dashboard is optional. If you want separate dashboards for sites on different domains or subdomains, add each as its own site in Plausible and connect each WordPress site using its corresponding domain and plugin token.

## Multilingual sites with WPML

If you run [WPML](https://wpml.org/) in **different domain per language** mode, you can connect each language domain to its own Plausible dashboard. Other WPML setups (a language directory like `/fr/` or a language subdomain) are tracked as a single site and need no extra steps.

1. [Add each language domain as its own site](add-website.md) in your Plausible account, for example `example.com`, `example.fr` and `example.de`.
2. In the plugin settings, open the **Language Domains** dropdown and select a language domain.
3. Its **Domain Name** is already filled in. Create a [plugin token](#connect-with-a-plugin-token) for that site, paste it into **Plugin Token** and click **Connect**.
4. Repeat for each language domain.

With **View stats in WordPress** enabled, the WordPress toolbar includes a separate dashboard link for each configured language domain.

## The settings screen

The full settings screen has a few options pre-enabled. Keep them as-is or turn off anything you don't need.

<div class="browser screenshot-padded">
<img alt="Plausible Analytics WordPress plugin settings with the connection to your Plausible account and the Enhanced measurements toggles" src={useBaseUrl('img/plausible-analytics-wordpress-plugin-settings.webp')} width="800" height="800" loading="lazy" decoding="async" />
</div>

## Enhanced measurements

The **Enhanced measurements** section is where you enable automatic tracking for common actions. Toggle one on and tracking starts immediately. Each goal or property appears in your dashboard as soon as its first event is recorded. [Ecommerce revenue](#track-ecommerce-revenue) has its own section below.

### 404 error pages

Enable **404 error pages** to track visits to missing pages. A **404** goal appears, with the missing path recorded as a property. [Full reference](error-pages-tracking-404.md).

### File downloads

Enable **File downloads** to track downloads of PDFs, documents, media and other common file types. A **File Download** goal appears. [Full reference](file-downloads-tracking.md).

### Outbound links

Enable **Outbound links** to track clicks on links pointing to other sites. An **Outbound Link: Click** goal appears. [Full reference](outbound-link-click-tracking.md).

### Form completions

Enable **Form completions** to track successful form submissions. Tested with Contact Form 7, WPForms, Ninja Forms and Elementor, and works with most other form plugins. A **WP Form Completions** goal appears. [Full reference](form-submissions-tracking.md).

### Search queries

Enable **Search queries** to track what people search for on your site. A **WP Search Queries** goal appears, with the search term, result count and source page recorded as properties.

### Authors and categories

Enable **Authors and categories** to send post authors, categories and custom taxonomies as [custom properties](/custom-props/introduction). You can then filter the dashboard by a specific author or category.

### Logged-in user status

Enable **Logged-in user status** to record whether a visitor is logged in, as a `user_logged_in` property available across your dashboard filters.

### Hash-based routing

Enable **Hash-based routing** if your site uses hash URLs such as `/#contact`. The hash is preserved in your **Top Pages** report. [Full reference](hash-based-routing.md).

## Cloaked affiliate links

Enable **Cloaked affiliate links** and enter the URL slugs you use for cloaked links, such as `/recommends/`. Clicks appear as a **Cloaked Link: Click** goal. [Full reference](custom-automatic-link-tracking.md).

## Query parameters

Enable **Query parameters** and enter the parameters you want to keep, such as `lang`. Matching values appear in the **Properties** tab. [Full reference](custom-query-params.md).

## Track custom events with CSS class names

You can track any button or element click as a goal without writing JavaScript. Tag the element with a CSS class directly in the WordPress editor.

1. Select the block you want to track to open the block menu.
2. Under **Advanced**, add a class in the **Additional CSS class(es)** field using the format `plausible-event-name=YourEventName`. For a signup button: `plausible-event-name=Signup+Submit` (a `+` becomes a space).

<div class="browser">
  <img alt="Add a CSS class name to a WordPress block" src={useBaseUrl('img/wordpress-css-class-name.png')} />
</div>

The event won't appear until you add a matching goal. In your [site settings](website-settings.md), open **Goals**, click **Add goal**, choose **Custom event** and enter the event name (`Signup Submit` for the example above). See [custom event goals](custom-event-goals.md) for the full reference.

### Send custom properties with events

Add custom properties to segment an event further. To record where a shared button was clicked, append `plausible-event-position=footer` to the class:

```
plausible-event-name=Signup+Submit plausible-event-position=footer
```

Properties show up automatically once the goal exists. See [custom properties](/custom-props/introduction) for more.

## Track ecommerce revenue

The plugin has built-in support for [WooCommerce](https://plausible.io/blog/woocommerce-analytics-plugin) and Easy Digital Downloads. Enable **Ecommerce revenue** in **Enhanced measurements** and the plugin automatically tracks these events:

- Add to Cart
- Remove from Cart
- Start Checkout
- Complete Purchase (including revenue)
- Visit `/product*`

It also records product properties (`product_name`, `product_cat`, `price`, `cart_total`, `quantity` and more) and builds a purchase funnel from product view to completed purchase, so you can see where customers drop off. No code or custom event setup is required.

With **Ecommerce revenue** on, the plugin also tracks the **Customer** role (WooCommerce) or the **Subscriber** role (Easy Digital Downloads), so purchases by logged-in customers are counted.

On WooCommerce, a direct add to cart link (`?add-to-cart=` in the address, for example in a newsletter or an ad) counts as Add to Cart only when the visitor comes from your own site or the link has a `utm_source`, `source` or `ref` parameter. Crawlers open these links without either, so untagged links aren't counted. Add a `utm_source` to the add to cart links you share.

<div class="browser screenshot-padded">
<img alt="Plausible dashboard filtered by a purchase goal with total revenue, average revenue and conversion rate" src={useBaseUrl('img/plausible-ecommerce-revenue-goal.webp')} width="1104" height="744" loading="lazy" decoding="async" />
</div>

If your store doesn't run on WooCommerce or Easy Digital Downloads, you can send revenue manually. See [ecommerce revenue tracking](ecommerce-revenue-tracking.md) for the full reference.

## View your stats inside WordPress

You can see your Plausible dashboard inside WordPress without visiting our website. Enable **View stats in WordPress** in the plugin settings, then open **Dashboard → Analytics** in the WordPress admin menu.

Stats are visible to administrators by default. Under **Show stats dashboard to additional user roles**, you can also grant access to editors, authors and contributors.

## Exclude specific pages from tracking

In **Exclude specific pages from being tracked**, add a comma-separated list of page paths to leave out of your stats. Each entry must start with `/` and omit the trailing slash. Use `*` as a wildcard, for example `/subdirectory-to-exclude*` to exclude everything under a directory.

## Exclude admins and other roles

By default the plugin doesn't track logged-in users, so your own visits and those of your editors and other users stay out of the stats. Visitors who aren't logged in are always tracked. In **Track analytics for user roles**, enable each role you do want to count. Logged-in users without a role on the site, such as multisite super admins visiting a subsite, aren't tracked. See [excluding visitors](excluding.md) for other ways to filter internal traffic.

## Disable the toolbar menu

By default the plugin adds a shortcut to the WordPress toolbar so you can jump to analytics for the page you're viewing. Toggle it off in the settings if you prefer a cleaner toolbar.

## Bypass adblockers with the proxy

Plausible's script is blocked far less than Google Analytics, but some blocklists block every analytics script regardless of privacy practices. The proxy serves our script as a first-party request from your own domain so you keep complete data.

In the **Bypass ad blockers** section, turn on **Enable proxy**. If you use a caching plugin, clear its cache afterward.

<div class="browser">
  <img alt="Enable the proxy in the Plausible WordPress plugin" src={useBaseUrl('img/plausible-wordpress-plugin-proxy.png')} />
</div>

The proxy uses WordPress' API with a randomly generated endpoint under `yourdomain.com/wp-json` and creates a randomly named file in `/wp-content/uploads/`. If you've set up a proxy elsewhere, such as a [Cloudflare Worker](proxy/guides/cloudflare.md), the plugin doesn't use it, so turn on this one instead. If stats stop after enabling the proxy or after a site migration, see [troubleshooting](#troubleshooting).

## Troubleshooting


### Admin visits are not showing

Our WordPress plugin doesn't track logged-in users by default, administrators included. This is intentional. If you want to track your own visits, go to the "Track analytics for user roles" section in the plugin settings and enable your role, such as Administrator.

### Proxy not recording stats after setup {#proxy-not-recording-stats-after-setup}

After enabling or changing the proxy, you must clear your cache. The correct sequence is:

1. Disable the proxy
2. Clear all caches (WordPress, hosting, Cloudflare)
3. Re-enable the proxy
4. Clear all caches again

Skipping any step often leaves a stale script in place that the verification tool cannot confirm.

### Proxy answers events with a 404

The proxy only accepts events for the domain in the plugin's **Domain Name** field, sent from your own site. It answers every other request with a 404 "No route was found" error. If the **Domain Name** is an old domain, for example after moving your site to a new domain, every event is rejected and no stats are recorded. Disabling and re-enabling the proxy doesn't help here. Enter your domain exactly as it's added to your Plausible account, then [connect a new plugin token](#connect-with-a-plugin-token) created for that site.

### Stats stopped after migrating or cloning your WordPress site

The proxy creates a randomly named file in `/wp-content/uploads/` and saves its full address. When you migrate or clone your site, that file path may no longer match what the plugin expects, or the address may still point to your old server. If the old server is offline, your pages can take a long time to load while browsers wait for the script. To fix this, disable the proxy, clear all caches, re-enable the proxy and clear all caches again. This forces the plugin to generate a fresh proxy file at the correct path on your new host. If your site also moved to a new domain, update the **Domain Name** too, as described [above](#proxy-answers-events-with-a-404).

### Proxy script is slow {#proxy-script-is-slow}

The plugin notifies you if the proxy takes too long (over 500ms) to send pageviews. This usually means the speed module failed to install automatically. To install it manually:

1. Access your server using (S)FTP, SSH or your host's file manager
2. Go to the plugin directory, usually `wp-content/plugins/plausible-analytics`
3. Open the `mu-plugin` directory inside it and copy `plausible-proxy-speed-module.php` to `wp-content/mu-plugins` (create the `mu-plugins` folder first if it doesn't exist)

### Plugin token showing as invalid {#plugin-token-showing-as-invalid}

Plugin tokens are site-specific. Make sure the token you are pasting was created for the exact domain you are trying to connect. Tokens always start with `plausible-plugin-`. If in doubt, create a new token in your Plausible site settings and connect it again.

### Token link doesn't do anything

Some browser privacy settings, extensions or ad blockers silently block the click. If nothing happens when you click the token link in the plugin settings, create the token manually instead:

1. Go to `https://plausible.io/YOURDOMAIN.COM/settings/integrations?new_token=WordPress`, replacing `YOURDOMAIN.COM` with your site's domain.
2. Click **Create Plugin Token** and copy the token.
3. Back in the plugin, paste it into the **Plugin Token** field and click **Connect**.

This opens the same page the link normally would, so the rest of the steps are identical.

### Connect button stays greyed out

If the plugin's settings page looks unstyled and the **Connect** button stays greyed out after you paste your plugin token, your browser isn't loading the plugin's settings scripts. An ad blocker or privacy extension is the usual cause. Open your WordPress admin in a private window with extensions turned off, or in another browser, then paste the token and click **Connect**.

### WP Rocket or another caching plugin is interfering

Performance and caching plugins can minify, combine or delay the Plausible script in ways that break tracking. If you see errors in the browser console related to the Plausible script, add the script URL to the exclusion list in your caching plugin's settings. The plugin includes fixes for the most common conflicts, so use it rather than adding the snippet by hand as well.

For problems that aren't specific to the plugin, such as no stats at all or your own visits missing, see [troubleshooting](troubleshoot-integration.md).

## What's next?

- [Set up goals](goal-conversions.md) to measure signups, purchases or any other key action
- [Import your Google Analytics history](google-analytics-import.md) to keep your stats continuous if you're switching from GA
- [Connect Data Studio](looker-studio.md) for custom reporting across your data sources
