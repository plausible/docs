---
title: Change your subscription plan
description: "How to upgrade or downgrade your Plausible subscription plan. Change your tier or billing frequency at any time with no long-term contracts."
---

import useBaseUrl from '@docusaurus/useBaseUrl';

Log in to your Plausible account. In the top right menu, click your account name and open the settings.

Under **Team** in the settings menu, go to the **Subscription** section and click the **Change plan** button.

<div class="browser screenshot-padded">
<img alt="Plausible Subscription settings with the Change plan button" src={useBaseUrl('img/plausible-subscription-settings.webp')} width="1112" height="879" loading="lazy" decoding="async" />
</div>

Select your new plan, tier and billing frequency (monthly or yearly), then click the button under that plan, such as **Upgrade to Business** or **Change billing interval**.

<div class="browser screenshot-padded">
<img alt="Plausible plan picker with the pageview slider, monthly or yearly billing and the Starter, Growth, Business and Enterprise plans" src={useBaseUrl('img/plausible-subscription-choose-plan.webp')} width="1300" height="739" loading="lazy" decoding="async" />
</div>

You'll see a summary of the change:

- **Due now** - a pro-rated amount reflecting what you've already paid and the time remaining on your current cycle. A negative amount means you have a credit balance that will automatically reduce your upcoming payments until it's used up.
- **Next payment** - the date and amount of your next regular payment.

Click **Confirm plan change** to apply.

<div class="browser screenshot-padded">
<img alt="Plausible plan change summary with the amount due now, the next payment and the Confirm plan change button" src={useBaseUrl('img/plausible-subscription-confirm-plan-change.webp')} width="1147" height="786" loading="lazy" decoding="async" />
</div>

Your subscription renews automatically and you can change or [cancel](cancel-subscription.md) at any time.

## Why a plan shows "Your usage exceeds this plan"

You can't choose a plan that includes less than your account uses. Hover over the message to see which limit it is: sites, team members or monthly pageviews.

- **Sites or team members:** remove the sites or team members above the plan's limit, then choose the plan.
- **Monthly pageviews:** we look at your last two complete billing cycles. The plan stays unavailable while both of them went over its pageview limit, with some leeway above it. As soon as one of the two cycles fits, you can choose it. On a trial, your pageviews over the last 30 days are used instead.

If a one-off traffic spike or bot traffic is keeping you from the plan that fits your usual traffic, [contact us](https://plausible.io/contact).

:::tip
Not sure which tier fits? Check your current usage in the **Subscription** section. You can also see [Choose the right subscription](subscription-plans.md) for guidance on how usage is calculated.

Dealing with a traffic spike? You can upgrade now to restore access and downgrade again once traffic drops. See [Traffic spikes and overages](subscription-plans.md#traffic-spikes-and-overages) for how it works.
:::
