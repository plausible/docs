---
title: Plausible pricing and subscription plans
sidebar_label: Pricing and plans
description: "Compare Plausible subscription plans. 30-day free trial, no credit card required. All tiers priced by pageviews, not seats."
---

import useBaseUrl from '@docusaurus/useBaseUrl';
import CtaBox from '@site/src/components/CtaBox';

Plausible gives you full control over your subscription. Choose a plan, pick monthly or yearly billing and upgrade or downgrade as your needs change. No long-term contracts.

<CtaBox
  headline="30-day free trial, no credit card required. Choose a plan when you're ready"
  link="https://plausible.io/register"
  linkText="Start free trial"
  secondaryLink="https://plausible.io/#pricing"
  secondaryText="View plans and pricing"
/>

## Which plan should I choose?

All plans start at the same pageview tiers. The difference is features and team size.

- **Starter**: one site, solo use, no team or sharing needed
- **Growth**: multiple sites, or need to invite team members, share dashboards with clients or save site segments and site notes for the whole team
- **Business**: need funnels, user journeys, revenue tracking, custom properties, a [consolidated view](consolidated-views.md) of several sites, Stats API or Data Studio (build custom dashboards and blend Plausible data with other sources like ad spend or CRM data)
- **Enterprise**: large scale, SSO, Sites API, managed proxy or raw data exports. See the [enterprise page](https://plausible.io/enterprise-web-analytics) or [contact us](https://plausible.io/contact) to discuss

[AI integration (MCP)](mcp.md) is included on all plans. Starter and Growth include 300 requests per hour and Business includes 600. API requests and MCP tool calls share this team-wide allowance across all keys and connections. The **API and MCP usage** tile in the **Subscription** section of your settings shows how many requests your team has made this hour. See [request limits](mcp.md#request-limits).

Compare full features and pricing on [our website](https://plausible.io/#pricing) or in the **Subscription** section of your settings. Save 2 months by choosing yearly billing.

All plans include a 30-day free trial, no credit card required. During the trial you have access to all Business plan features and limits, so you can explore the full product before choosing a plan.

Not sure which plan fits? When you [choose a plan](https://plausible.io/billing/choose-plan) in your account, the page shows your billable pageviews over the last 30 days, selects the pageview tier that covers them and marks the plan that fits your usage and the features you've been using as **Recommended**. On a trial, it's worth checking near the end, once it covers a full month of your traffic.

Our 15% discount is available only to nonprofits, educational institutions and open-source projects. It applies to Business plans with annual billing only. See [nonprofit and education pricing](nonprofit-and-education-pricing.md) for eligibility and how to apply.

## Need more than 10 sites?

Business includes up to 10 sites. For more, we add extra sites to your Business plan in blocks. You keep the same pageview tier and every Business feature:

| Sites | Added to your Business price | On yearly billing |
|---|---|---|
| Up to 500 | $50/month | $500/year |
| Up to 1,000 | $100/month | $1,000/year |
| Up to 2,000 | $200/month | $2,000/year |

Larger blocks continue in steps of 1,000 sites. That's 10 cents a month per site once a block is full. For example, Business with 10k monthly pageviews and up to 500 sites is $69 a month instead of $19. Your pageview tier and all Business features stay the same, and you can add sites as you go up to your block's limit, with no plan change each time.

To get it, [contact us](https://plausible.io/contact) with the number of sites you need and your monthly pageviews. We set up the plan in your account, and you choose it on your [billing page](https://plausible.io/billing/choose-plan) whenever you're ready. Nothing changes until you do, and if you're already subscribed, the switch is prorated against what you've paid for the current billing cycle. In your settings it's then shown as **Enterprise** (see [why](billing.md#why-does-my-subscription-say-enterprise)), with the same features as Business.

## Need more than 10 team members?

Business includes up to 10 team members. Each extra person is $15 a month ($150 a year on yearly billing), and you pay only for the people you add. For example, Business with 10k monthly pageviews and 12 team members is $49 a month instead of $19.

[Contact us](https://plausible.io/contact) with the number of people who need to log in. We set it up the same way as extra sites: the plan appears on your billing page for you to choose, the switch is prorated, and all Business features stay the same.

If some people only need to see the stats, a [shared link](shared-links.md) gives them read-only access without counting toward your limit.

## Need more API requests?

Business includes 600 requests an hour, shared by your team's API keys and MCP connections. For more, each extra 1,000 requests an hour on top of those is $100 a month ($1,000 a year on yearly billing): up to 1,600 requests an hour for $100 a month, up to 2,600 for $200, and so on. For example, Business with 10k monthly pageviews and up to 2,600 requests an hour is $219 a month instead of $19.

[Contact us](https://plausible.io/contact) with roughly how many requests an hour you need. We set it up the same way as extra sites: the plan appears on your billing page for you to choose, the switch is prorated, and all Business features stay the same.

## Enterprise features

Enterprise includes everything in Business plus the features below. You don't need to take all of them: SSO, the Sites API and a managed proxy can each be added to a Business plan on their own. Scheduled raw event data exports come with the full Enterprise plan.

- **SSO (Single Sign-On)**: log in via your existing identity provider using SAML 2.0. See [SSO documentation](sso.md).
- **Sites API**: create and manage sites programmatically. See [Sites API documentation](sites-api.md).
- **Managed proxy**: we handle the proxy setup and maintenance for you. See [proxy options](proxy/introduction.md).
- **Scheduled raw event data exports**: event- and session-level data delivered daily to your S3-compatible object storage. See [raw event data exports](raw-data-export.md).

Enterprise can also go beyond our standard monthly pageview tiers. More sites, team members and API requests are available on Business too, as described above.

These plans are not self-serve like Growth or Business. [Contact us](https://plausible.io/contact) with what you need and your monthly pageviews, and we'll set up a plan for you to choose on your billing page. If you only need higher limits or one of these features, we set up just that.

Larger annual plans can be paid by invoice and bank transfer as well as by card. For an overview of Enterprise features and how purchasing works, see our [enterprise page](https://plausible.io/enterprise-web-analytics). For security and privacy reviews, see our [security and compliance documentation](https://plausible.io/compliance). For vendor details, payment information and purchasing documents, see our [procurement page](https://plausible.io/procurement).

Every custom plan is shown as **Enterprise** in the **Subscription** section of your settings, including plans that only raise a limit such as the number of sites or team members. The Enterprise features listed above are part of your plan only if they were added to it.

## How usage is calculated

Your subscription tier is based on the total number of **pageviews** and **[custom events](custom-event-goals.md)** across all the sites in a team. Each team has its own subscription, so if you are a member of multiple teams, each is billed independently.

Custom events include outbound link clicks, file downloads, form submissions, 404 error tracking and any manually tracked events. Adding a [pageview goal](pageview-goals.md) does not count towards your usage.

Team member limits are calculated separately from traffic. Full team members, site guests and pending invitations count toward the limit. Email report recipients and people who view shared links do not. See [how the team member limit is counted](users-roles.md#how-the-team-member-limit-is-counted) for the full rules.

Check your current usage in the **Subscription** section of your settings and pick a tier that matches.

<div class="browser screenshot-padded">
<img alt="Plausible Subscription settings showing the Pageview usage, Site and team usage and API and MCP usage tiles" src={useBaseUrl('img/plausible-subscription-settings.webp')} width="1112" height="879" loading="lazy" decoding="async" />
</div>

## Traffic spikes and overages

You will never be charged extra for an occasional traffic spike. No surprise fees, no stats interruption, no unexpected charges.

A single month over your limit requires no action. If your traffic drops back within your tier the following month, nothing happens and no upgrade is needed. This is common with seasonal traffic, viral posts or one-off campaigns.

In the **Subscription** section of your settings, we'll show an early notice when you exceed your monthly pageview limit, even if you use the whole month's allowance in a single day. You'll also see a notice if you exceeded your limit in the previous month. No upgrade is required for a single month over your limit. These notices give you time to plan ahead or arrange budget approval if higher traffic continues.

If pageviews exceed your tier for **two consecutive months**, we'll notify you and ask you to upgrade to a tier that fits your new traffic levels. The upgrade is pro-rated so you only pay the difference for the remaining time on your current billing cycle.

If you don't upgrade within a week of our notice, your dashboards will be temporarily locked. Even while locked, your stats continue to be collected in the background and you still have full access to your site, team and account settings. Dashboards are automatically unlocked at the start of the next billing cycle if your usage drops back within your subscription limits. You can also unlock them at any time by upgrading to the appropriate tier.

If the higher traffic turns out to be temporary, you can upgrade to restore access and then downgrade again once your traffic drops. Downgrades are pro-rated too, so you won't lose out. You're never locked into a higher plan when your usage no longer requires it. This works the same way on both monthly and yearly billing. See [billing FAQ](billing.md#what-happens-if-i-exceed-my-pageview-limit) for step-by-step guidance if your dashboard is currently locked.


<div class="browser">
    <img alt="Plausible pageview limit exceeded" src={useBaseUrl('img/v2/pageview-limit-exceeded.webp')} />
</div>

## Managing your subscription

Everything is self-serve in the **Subscription** section of your settings:

- **[Change your plan](change-plan.md)** - switch tiers, change billing frequency or move between plans. All changes are pro-rated.
- **[Cancel your subscription](cancel-subscription.md)** - you keep access to your stats until the end of the current billing period.
- **[View and save invoices](download-invoices.md)** - access invoices, save them as PDFs, add VAT numbers and change your billing address.

Have a question? Check the [Billing FAQ](billing.md) or [contact us](https://plausible.io/contact).
