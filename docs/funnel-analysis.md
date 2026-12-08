---
title: Funnel analysis
description: "Measure drop-off across multi-step conversion paths with Plausible's funnel analytics. Define a sequence of steps and see exactly how many visitors complete each one."
---

import useBaseUrl from '@docusaurus/useBaseUrl';
import PlanFeatureNote from '@site/src/components/PlanFeatureNote';

Define a sequence of steps and measure how many visitors complete each one. Use funnel analysis to find where people drop off and improve your conversion rate.

<PlanFeatureNote feature="funnel-analysis" plan="business" label="Funnel analysis" />

- Build a funnel from any pages and events on your site
- Choose between three funnel types: sequential (all steps are required, with other activity allowed between them), flexible (only the first and last steps are required) or strict (all steps must happen in exact consecutive order)
- With the conversion rate you understand the percentage of visitors who started the user flow and ended with a conversion event
- With the percentage drop-off between the individual funnel steps, you can spot where you lose the most visitors. A step with an unusually large drop-off is usually the best place to start optimizing
- Revenue-enabled goals show the revenue generated at the relevant funnel steps, including revenue per visitor in the step details
- Enable a date comparison to compare step completion and the overall funnel conversion rate against a previous or custom period
- You can get more granular by [using filters](filters-segments.md) to segment your audience. Filter conversion funnels by marketing campaign, referral source, landing page, device or location

<div class="browser">
<img alt="Funnel analysis with revenue and a previous-period comparison" src={useBaseUrl('img/funnel-analysis-revenue-comparison.png')} />
</div>

## How funnel conversions are counted

Your funnel type determines which steps visitors need to complete to count as converted.

**Sequential funnel (default):** Visitors must complete all the steps in order, but they can visit other pages or trigger other events in between.

**Flexible funnel:** Visitors must complete the first step and then the last step, but can skip any or all of the middle steps. Other pages and events are allowed in between. For example, in a "View product → View details → Purchase" funnel, visitors who view a product and then purchase count as converted whether or not they view the details. Use this to measure conversion from start to finish while accounting for visitors who take different paths along the way.

**Strict funnel:** Every step must happen in exact consecutive order with no other actions in between. Use this when you want to measure a tightly defined path and any detour should disqualify the visitor.

In every funnel type, visitors need to complete the steps within 24 hours of the first step and on the same day, since a visitor who comes back on a later day is counted as a new visitor. A visitor who adds a product to the cart and buys it the next day doesn't reach the last step of the funnel, although the purchase still counts as a goal conversion.

Each funnel has one defined list of steps. Flexible funnels let visitors skip middle steps, but branching or conditional paths are not supported. If you need to compare two different paths, create two separate funnels.

Funnels also work across your main domain and its subdomains ([see more](subdomain-hostname-filter.md)), and you don't need to worry about visitors briefly leaving your site to complete actions on external services like Stripe's payment page or other third-party gateways. Plausible treats the returning visit as part of the same session, so your funnel will accurately track the complete conversion sequence.

## How to set up the conversion funnel analysis

- Go into your [site settings](website-settings.md) and click on **Funnels** in the left-hand sidebar

- Click the **Add funnel** button to create a funnel.

- Give your funnel a name in the **Funnel name** field.

- Define your funnel by adding the steps you expect a visitor to take before a conversion, a purchase or a sign up. For each step, start typing and pick a page or event, such as `/pricing` or `Signup`. The list shows what visitors did on your site in the last 30 days and any goals you've set up. You need 2 to 8 steps. To match a group of pages like `/blog/*`, a scroll depth, a specific property value or revenue, [set up a goal](goal-conversions.md) first and then pick it here. If you want a step to match only a specific variation of a custom event, use a [property-filtered goal](/custom-props/for-custom-events#create-property-filtered-goals).

<div class="browser screenshot-padded" style={{maxWidth: '480px'}}>
<img alt="Plausible Add funnel form with a searchable list of custom events and pages to pick as funnel steps" src={useBaseUrl('img/plausible-funnel-step-picker.webp')} width="592" height="766" loading="lazy" decoding="async" />
</div>

- Under **Funnel type**, choose **Sequential**, **Flexible** or **Strict**. Sequential is selected by default. Choose Flexible if visitors can skip middle steps, or Strict if every step must follow the previous one without other activity in between.

- Click on the **Add funnel** button after you've defined the steps you want to measure

Funnels appear at the bottom of your dashboard as soon as the first visit is tracked on the funnel steps.

## How to edit existing funnels

- Go into your [site settings](website-settings.md) and click on **Funnels** in the left-hand sidebar

- Click on the edit icon on the right-hand side of the funnel that you'd like to edit.

- Change the funnel name, edit the steps of your funnel or choose **Sequential**, **Flexible** or **Strict** under **Funnel type**

- Click on the **Update funnel** button

## When to use funnel analysis

Use funnels when you want to measure how many visitors complete a specific multi-step sequence and where most of them drop off. Good candidates:

- A signup or onboarding flow (landing page → signup form → confirmation)
- An ecommerce checkout (product page → cart → checkout → order confirmation)
- A content conversion (blog post → email capture → thank you page)
- A trial-to-paid flow (trial signup → feature usage → upgrade page)

If you just want to count how many people reached a single page or clicked a button, a [pageview goal](pageview-goals.md) or [custom event goal](custom-event-goals.md) is simpler. Funnels are most useful when the sequence of steps matters. If you do not have a specific path in mind and want to discover what visitors actually do, use [user journeys](user-journeys.md) instead.

## Funnel examples

**SaaS trial signup**

A typical SaaS funnel might look like:

1. Pricing page (`/pricing`)
2. Registration page (`/register`)
3. Onboarding step one (`/onboarding/step-1`)
4. Dashboard (`/app/dashboard`)

This shows you how many visitors who viewed pricing actually made it to the dashboard. A big drop between step 1 and 2 means the pricing page is not convincing. A big drop between 3 and 4 means onboarding is losing people.

**Ecommerce checkout**

1. Product page (a [pageview goal](pageview-goals.md) with a wildcard like `/products/*`)
2. Cart (`/cart`)
3. Checkout (`/checkout`)
4. Order confirmation (`/checkout/order-confirmed`)

Choose **Flexible** if visitors might skip the cart and go directly to checkout. Visitors who view a product and then reach the order confirmation count as converted, even if they skip the cart or checkout steps in your funnel.

**Content to email signup**

1. Blog post (a pageview goal for `/blog/*` covers all posts)
2. Email signup page (`/newsletter`)
3. Thank you page (`/newsletter/confirmed`)

## Interpreting funnel results

**Drop-off rate by step**

In sequential and strict funnels, the drop-off between steps helps you spot possible friction. Focus on the step with the _largest proportional_ drop rather than the lowest absolute number.

In a flexible funnel, the overall conversion rate measures how many visitors completed the first step and then the last, regardless of the middle steps. Middle-step counts still show visitors who followed the defined sequence up to that point. The last step can therefore have more visitors than a middle step. A visitor missing from a middle step may have skipped it and still converted, so a drop there does not necessarily mean a lost conversion.

**What counts as a normal drop-off**

There is no universal benchmark. A pricing → signup funnel might convert at 5-15%. A cart → purchase funnel might be 40-70%. Compare your current funnel against previous periods using the date range selector rather than industry averages.

**Revenue in funnels**

If a funnel contains a [revenue-enabled goal](ecommerce-revenue-tracking.md), the relevant step shows the revenue generated by visitors who reached it. Hover over the step for the exact revenue and revenue per visitor. When comparing date ranges, revenue is shown for both periods.

**Using filters to diagnose drop-off**

Filter your funnel by traffic source, country or device to see whether drop-off is concentrated in a specific segment. For example: if mobile users drop off at step 2 at twice the rate of desktop users, the issue is likely a UX problem on mobile at that step.

**Zero conversions on a step**

If a step shows 0 conversions, check that the step is set up correctly and that the page URL in the funnel matches exactly what Plausible records. Use the Top Pages report to confirm the exact URL format being recorded.

## Troubleshooting funnels

### Funnel shows no data

If a funnel shows no data, check the date range first. The funnel uses the same date range as your dashboard, so pick a period when visitors went through the steps.

Then confirm each step matches what Plausible records. A page path or event name that is slightly different from what your site sends will produce zero entries at that step. Use the Top Pages or Goals reports to verify the exact values.

### Numbers seem lower than expected

Check your **Funnel type**. In a strict funnel, any other page load or event between two steps breaks the required sequence. Choose **Sequential** if visitors should complete every step but can do other things in between.

Sequential funnels still require every step. If visitors can convert without completing the middle steps, choose **Flexible** to include them in the final conversion count.

### You need more than 8 steps

Funnels are limited to 8 steps. If your flow is longer, split it into two funnels at a logical midpoint. For example, an acquisition-to-activation flow can be split into an acquisition funnel (landing page to signup) and an activation funnel (signup to first key action). Compare the two completion rates to find where the bigger drop-off is.

### A step shows zero conversions

If one step shows zero while earlier steps have data, that step is likely misconfigured or has not fired in the selected date range. See the [custom event troubleshooting guide](custom-event-goals.md#custom-event-not-showing-up) for how to verify events are firing correctly.

---

## What's next?

- Track [ecommerce revenue](ecommerce-revenue-tracking.md) alongside your funnels to see which paths generate the most sales
- Use [filters and segments](filters-segments.md) to compare funnel performance across different traffic sources or campaigns
- Use [property-filtered goals](/custom-props/for-custom-events#create-property-filtered-goals) as funnel steps to track specific event variations, such as a sign-up for a particular plan
- Explore open-ended visitor paths with [user journeys](user-journeys.md): useful when you want to discover flows rather than measure a predefined sequence

To learn more about conversion funnel optimization, [head to our blog](https://plausible.io/blog/funnels-conversion-optimization).
