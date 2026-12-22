---
title: Custom event tracking
description: "Track button clicks, signups and any custom action in Plausible using CSS class names or JavaScript. No tag manager needed for most use cases."
---

import useBaseUrl from '@docusaurus/useBaseUrl';
import CtaBox from '@site/src/components/CtaBox';

:::note
If you use the custom events feature, then these count towards your billable monthly pageviews.
:::

Custom events let you measure button clicks, subscription signups or any other action you want visitors to take. There are two ways to set them up:

- **Using CSS class names**: add a class to any HTML element you want to track. No JavaScript required. This is the easiest approach for most use cases and is covered in the first section below.
- **Using JavaScript**: call the `plausible()` function directly for more advanced tracking needs such as dynamic values, conditional logic or tracking non-click interactions. See the [manual JavaScript approach](#trigger-custom-events-manually-with-a-javascript-function) section.

If you're using WordPress or Google Tag Manager, you can set up custom events with our [WordPress plugin](wordpress-integration.md#track-custom-events-with-css-class-names) or [GTM template](google-tag-manager-integration.md#create-custom-event-tags) without writing code. Plausible also offers automated tracking for [outbound link clicks](outbound-link-click-tracking.md), [file downloads](file-downloads-tracking.md) and [form submissions](form-submissions-tracking.md) straight from your site settings, [pageview goals](pageview-goals.md) for tracking visits to specific pages and [404 error pages](error-pages-tracking-404.md) with a small snippet of code.

<CtaBox
  headline="Testing this workflow for your site? Custom events work during the free trial, no credit card required"
  link="https://plausible.io/register"
  linkText="Start free trial"
/>

## Add a CSS class name to the element you want to track on your site

Tag the site element you want to track with a CSS class name. How to do this varies depending on the site builder, CMS or framework you've used to build your site.

For instance, if you're using WordPress, you can click on any block element you want to track such as a button. This will open up the block menu on the right-hand side of your screen.

<div class="browser">
<img alt="Click on any WordPress block element you want to track such as a button" src={useBaseUrl('img/wordpress-button-css-class-name.png')} />
</div>

You can then click on "Advanced" and add a CSS class name in the "Additional CSS class(es)" field. Add the CSS class name in this format: `plausible-event-name=MyEventName`. For instance, if you want to track clicks on a button, you could use: `plausible-event-name=Button+Click`.

To represent a space in an event name, use a `+` sign. For example: `plausible-event-name=Button+Click` will display as `Button Click` in your dashboard.

<div class="browser">
<img alt="Add a CSS class name in the 'Additional CSS class(es)' field" src={useBaseUrl('img/wordpress-css-class-name.png')} />
</div>

### You can also add class names directly in HTML

If you can edit the raw HTML code of the element you want to track, you can also add the classes directly in HTML. For example:

```html
<!-- before -->
<button>Click Me</button>

<!-- after -->
<button class="plausible-event-name=Button+Click">Click Me</button>
```

Or if your element already has a class attribute, just separate the new ones with a space:

```html
<!-- before -->
<button class="some-existing-class">Click Me</button>

<!-- after -->
<button class="some-existing-class plausible-event-name=Button+Click">Click Me</button>
```

### Verify that the CSS classes were added correctly

After adding the class, please go back to your site, and verify that the class attribute got added with the exact required format. You can check it by right-clicking the element and inspecting it. This will show you the HTML code of the element.

In some cases, the tracking classes might be added to a wrapper `<div>` element (parent to the element you want to track), but don't worry, Plausible will still be able to track clicks on the child element if its parent has the necessary classes.

Some CMSs like Webflow do not support an equals sign (`=`) in the classnames. If you add a class attribute with the value `plausible-event-name=Signup`, but when you go back to your page and inspect the element, it might have `class="plausible-event-name-Signup"` (equals sign replaced with a hyphen). If that's the case, use a double dash (`--`) instead of the equals sign. For example: `plausible-event-name--signup`.

If your CMS does not support adding CSS classes, please expand the following section of instructions.

<details>

<summary>

### My site builder does not support adding CSS classes

If you're unable to add the classnames in your page editor, there's still a way for you to track custom events. This method includes copying and pasting some JavaScript code onto your page. You can expand this section and follow step-by-step instructions.

</summary>

This approach will be using the `id` attribute of your element, to add the CSS classes dynamically with JavaScript. The `id` attribute should already be present on your element in most site builders.

<h3>

1. Verify that your element has an `id` attribute

</h3>

Go to your website, right-click and inspect the element you want to track, which will show you the HTML code of that element. If there is the `id="...."` attribute, no matter the value, you can proceed to step 3.

<h3>

2. Add an `id` attribute in your CMS

</h3>

If the element you want to track does not have an `id` attribute by default, you can try adding one in the edit mode of your CMS. However, if you don't have that option, then this approach will be impossible and you will have to check out the section at the bottom of this page - [implementing custom events manually with JavaScript](#trigger-custom-events-manually-with-a-javascript-function).

<h3>

3. Add the JavaScript code to your page

</h3>

Once you have the `id` attribute, you can use it to add the CSS classnames dynamically with JavaScript. Here's the code that does that:

```html
<script>
    var toTag = [
        {
            elementId: 'my-element-id',
            classes: 'plausible-event-name=<event_name>'
        }
    ]

    document.addEventListener('DOMContentLoaded', function (_e) {
        toTag.forEach(function (tagObject) {
            var element = document.getElementById(tagObject.elementId)
            tagObject.classes.split(' ').forEach(function (className) {
                if (element) { element.classList.add(className) }
            })
        })
    })
</script>
```

You should copy this code into the `<head>` section of your page, and make the following adjustments to it:

1. In the line that says `elementId: 'my-element-id`, replace `my-element-id` with the `id` value from step 2 or 3.
2. In the line that says `classes: 'plausible-event-name=Event+Name'`, replace `Event+Name` with your desired custom event name. This will be the goal name that will be displayed in your dashboard later.

Once you have this script inserted on your page, Plausible will be able to track your element.

<h3>

4. Want to track multiple elements?

</h3>

If you want to track multiple elements across your site, you can use the same code from step 3 on all of your pages. The only modification you will have to make, is list as many pairs of `elementId` and `classes` as you want. For example, if you want to track three elements:

```javascript
var toTag = [
    {
        elementId: 'id-1',
        classes: 'plausible-event-name=My+First+Goal'
    },
    {
        elementId: 'id-2',
        classes: 'plausible-event-name=My+Second+Goal'
    },
    {
        elementId: 'id-3',
        classes: 'plausible-event-name=My+Third+Goal'
    },
]
```

</details>

## Create a custom event goal in your Plausible account

When you send custom events to Plausible, they won't show up in your dashboard automatically. You'll have to configure the goal for the conversion numbers to show up.

To configure a goal, go to [your website's settings](website-settings.md) in your Plausible account and visit the **Goals** section. You should see a list of current goals with a prompt to add a goal.

Click the **Add goal** button and choose **Custom event**.

Enter the name of the custom event you are triggering. The name must match the one you added as a CSS class name on your site for conversions to appear in your analytics dashboard. So in our example where you added a CSS class name `plausible-event-name=Button+Click`, the goal to add to your Plausible account is `Button Click` (plus is replaced by a space).

### Narrow goals with custom properties

When creating a custom event goal, you can optionally narrow it down using custom properties. This lets you turn a broad goal into a more specific one by matching only events with certain property values, letting you track something like “Purchase (Business – yearly)” as its own goal rather than grouping all purchases together. [Learn how to set up property-filtered goals](/custom-props/for-custom-events#create-property-filtered-goals).

<div class="browser screenshot-padded" style={{maxWidth: '480px'}}>
<img alt="Plausible Add goal form for a Purchase custom event narrowed down by plan and billing_cycle custom properties" src={useBaseUrl('img/plausible-goals-custom-properties.webp')} width="464" height="665" loading="lazy" decoding="async" />
</div>

Next, click on the **Add goal** button and you'll be taken back to the Goals page. When you navigate back to your Plausible dashboard, you should see the number of visitors who triggered the custom event. Custom events are listed at the bottom of your dashboard and will appear as soon as the first conversion has been tracked.

If you've already sent custom events to Plausible that aren't set up as goals yet, you'll see the following message after you choose **Custom event**:

<div class="browser">
<img alt="Add all custom event goals in a single action" src={useBaseUrl('img/add-all-event-goals.png')} />
</div>

Click **Add [number] events** to add all of them as goals in one go, or **Add manually** to set up a single goal yourself. If you end up not wanting to see some of them on the dashboard, you can simply remove them from the list.

That's it. You can now check out your goal conversions on the dashboard.

## Edit a Custom Event Goal

To edit a custom event goal, start by locating the custom event goal you want to update in the Goals list. Click the pencil icon next to it, which will bring up the goal editing form.

<div class="browser screenshot-padded">
<img alt="Edit goal button next to each goal in the Plausible site settings Goals list" src={useBaseUrl('img/plausible-goals-edit.webp')} width="1104" height="1020" loading="lazy" decoding="async" />
</div>

From the pop up, you can select a new custom event from the dropdown menu that matches the updated custom event you want to track. You can also edit the display name. Or add custom properties to filter the goal by specific values.

Once you’ve made the necessary changes, click "Update goal" and your updated settings will be applied immediately.

## Enhanced goal conversion tracking

### Monetary values to track ecommerce revenue

You can also send dynamic monetary values alongside custom events to track revenue attribution. Here's how to set up the [ecommerce revenue tracking](ecommerce-revenue-tracking.md).

### Attach custom properties

You can attach custom properties to events to collect additional context alongside goal conversions. [See how to set up custom properties](/custom-props/for-custom-events).

#### Automatically attached properties

##### `url`

For clicks on links (`<a>` elements) tagged with `plausible-event-name=...`, we automatically track where the link is pointing (its `href` property). 

:::note
This property is not automatically attached when the tagged `<a>` element is within `<svg>` tags.
:::

There's no additional processing on our side for this value and the value of `href` is stored in full. If you're tagging links that contain sensitive data, you may want to stop this value from being sent. You can do so by providing the following `transformRequest` option when initializing the tracker.

```javascript
function omitAutomaticUrlProperty(payload) {
  if (payload.p.url) {
    delete payload.p.url
  }
  return payload
}

plausible.init({
  transformRequest: omitAutomaticUrlProperty
  // ... your other init options
})
```

### Create funnels to optimize your conversion rate

After you have the custom events in place, you can start creating [marketing funnels](funnel-analysis.md) to uncover possible issues, optimize your site and increase the conversion rate. You can also use the [Explore tab](user-journeys.md) to trace the visitor paths that lead to your custom events.

## Custom event not showing up?

### Have you created the goal in your site settings?

Sending an event from your site is not enough. You must also create a matching goal in your [site settings](website-settings.md) under **Goals**. Until you do, the event is received by Plausible but nothing appears in your dashboard. See the [Create a custom event goal](#create-a-custom-event-goal-in-your-plausible-account) section above for the steps.

### Does the goal name match exactly?

The goal name in your Plausible site settings must match the event name your site is sending, character for character including capitalisation.

The most common mismatch comes from the `+` sign in CSS class names. The class `plausible-event-name=Button+Click` sends the event name `Button Click` (plus replaced by space). If you created a goal called `Button+Click` instead of `Button Click`, nothing will be counted.

### Has the event fired at least once?

Goals count every matching event in the selected date range, including events your site sent before you created the goal. If the goal still shows nothing, check the date range, then trigger the event on your site and check the dashboard again.

### Did your CMS replace the equals sign?

Webflow and some other site builders replace `=` with `-` when saving CSS class names. If you added `plausible-event-name=Signup` but the rendered HTML shows `plausible-event-name-Signup`, the event name will not be read correctly.

Use a double dash instead of the equals sign: `plausible-event-name--Signup`. Plausible treats `--` and `=` identically.

### How to verify the event is actually being sent

Open your browser developer tools and go to the **Network** tab. Trigger the action you are tracking and look for a request to `plausible.io/api/event`. If you see the request, check the response headers for `x-plausible-dropped: 1`. When that header is present, the event reached Plausible but was not recorded. Check [your site's exclusion rules](excluding.md) and make sure the site is added to your Plausible account. If you use a VPN, try temporarily disconnecting it: some VPN IP ranges overlap with data centers and are filtered out.

If you see no request at all, the CSS class name was not added correctly or the Plausible script is not loading on that page. The script also doesn't send events from localhost by default.

### GTM events not firing

If you set up custom events through [Google Tag Manager](google-tag-manager-integration.md), use GTM's built-in **Preview** mode to confirm the tag is firing. Check that your trigger conditions match the actual interaction and that the tag is published, not just saved as a draft.

### Custom properties showing as (none)

`(none)` can appear for several reasons, including sending a `null` or `undefined` value, sending the property with some events but not all, or viewing the Properties tab without a custom event filter applied. See [Custom Properties: (none) values](/custom-props/introduction#none-values) for the full explanation. For troubleshooting: confirm the property value is not `null` or `undefined` at the moment the event fires, and that the property name is spelled exactly the same way in every event call.

---

<details>

<summary>

## Trigger custom events manually with a JavaScript function

</summary>

For more specific tracking needs, you will have to write the JavaScript yourself. Here's what triggering a custom event looks like:

```javascript
plausible('Signup')
```

The first argument to this function ("Signup" in this case) is the name of your custom event (i.e. the name of your goal).

The second (optional) argument to the `plausible` function is an object that supports the following options:

* `callback` - a function that is called for every event after it's logged, ignored or errored.
* `props` - an object with custom properties. See examples of [custom properties for events](/custom-props/for-custom-events).
* `revenue` - an object with revenue tracking fields. See [revenue tracking examples](ecommerce-revenue-tracking.md).
* `interactive` - whether to include the event in bounce rate calculations (defaults to true).

Here's an example of the options argument using the `callback` and `props` options.

```javascript
plausible('Download', {callback: callback, props: {method: 'HTTP'}})

function callback(result) {
  if (result && result.status) {
    console.debug("Request to plausible done. Status:", result.status)
  } else if (result && result.error) {
    console.log("Error handling request:", result.error)
  } else {
    console.log("Request was ignored")
  }
}
```

To mark an event as non-interactive, you can set the `interactive` argument to `false`. This will exclude the event from bounce rate calculations.

```js
plausible('Custom Event', {interactive: false})
```

<h3>

Example: Tracking audio and video elements

</h3>

1. Give your audio or video element an `id` attribute to use it with JavaScript. If it already has an `id`, feel free to use that instead of `trackedMedia` in this example.

```html
<audio id="trackedMedia" controls src="your_audio.mp3">
    Your browser doesn't support this audio element
</audio>
```

2. Add the below script to your HTML page with the media element. In order to be able to use the media element with JavaScript, the script should be inserted **after** the media element itself. It is safe to insert it at the end of the `<body>` section, just before the closing `</body>` tag.

```html
<script>
    var mediaElement = document.getElementById('trackedMedia')

    // Set a flag to ignore the case where playing has already started and is resumed from paused state
    var mediaAlreadyStarted = false

    // Listen to the 'play' event on the media element. Ignore if already started playing and not finished yet
    mediaElement.addEventListener('play', function (e) {
        if (!mediaAlreadyStarted) {
            mediaAlreadyStarted = true
            plausible('Media Played')
        }
    })

    // Listen to the 'ended' event on the media element to reset the flag and start listening again
    mediaElement.addEventListener('ended', function (e) {
        mediaAlreadyStarted = false
    })
</script>
```

The same code also applies for `<video>` elements. Feel free to replace `Media Played` with a more suitable name for your custom event.

</details>

## What's next?

- [Attach custom properties](/custom-props/for-custom-events) to your events to track additional context like plan type, product name or coupon code alongside conversions
- [Add revenue values](ecommerce-revenue-tracking.md) to purchase or checkout events to track ecommerce revenue attribution
- [Build a funnel](funnel-analysis.md) using your custom events as steps to see where visitors drop off between landing and converting
- [Filter your dashboard by goal](filters-segments.md) to see which sources and pages drive the most conversions for each event
- [Track Core Web Vitals](core-web-vitals.md) as a custom event to see how each page scores on LCP, INP and CLS
- [Count visitors who stay longer than a set time](time-spent-tracking.md), such as five minutes on a page, as a goal
- [Track impressions and clicks](content-impressions-tracking.md) on banners and other blocks to compare how often they're seen with how often they're clicked
