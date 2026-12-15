---
displayed_sidebar: someSidebar
title: Adding Plausible to Next.js
sidebar_label: Next.js
description: "Add Plausible Analytics to a Next.js App Router project with the official @plausible-analytics/tracker package or the script tag. Covers custom events and proxying."
---

import CtaBox from '@site/src/components/CtaBox';

Here's how to add Plausible Analytics to your Next.js app. These steps use the App Router. There are two ways to install Plausible: the official [NPM package](npm-package.md) or the [script tag](plausible-script.md).

<CtaBox
  headline="Add privacy-friendly analytics to your Next.js app. Try Plausible free for 30 days, no credit card required."
  link="https://plausible.io/register"
  linkText="Start free trial"
  platform="Next.js"
/>

The script tag is the simplest setup and picks up changes from your Plausible site settings. Choose the NPM package if you want to bundle the tracker with your app or pin its version. Use one method to avoid counting pageviews twice.

## Option 1: Install with the NPM package

The package bundles the tracker into your own build, so you can control the version that runs on your site and use `track` for custom events with types. Read more in the [NPM package guide](npm-package.md).

### Install the package

```bash
npm install @plausible-analytics/tracker
```

### Initialize Plausible on the client

The tracker needs browser APIs, so `init` has to run on the client. Create a client component that calls `init` once:

```tsx title="app/plausible-analytics.tsx"
'use client'

import { useEffect } from 'react'
import { init } from '@plausible-analytics/tracker'

let initialized = false

export default function PlausibleAnalytics() {
  useEffect(() => {
    if (initialized) return
    initialized = true

    init({
      domain: 'example.com'
    })
  }, [])

  return null
}
```

Use the domain exactly as you added it to your Plausible account. `init` can only be called once and throws an error on a second call. The `initialized` flag keeps it from running twice when React Strict Mode runs effects twice in development.

Then render the component once in your root layout:

```tsx title="app/layout.tsx"
import PlausibleAnalytics from './plausible-analytics'

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en">
      <body>
        <PlausibleAnalytics />
        {children}
      </body>
    </html>
  )
}
```

Pageviews are tracked automatically, including navigation between pages with `next/link`. Optional measurements such as outbound links and file downloads are off by default. Turn them on in `init`. See all [configuration options](npm-package.md#enable-optional-measurements-in-your-code).

### Track custom events

Import `track` in any client component and give it the name of a [custom event goal](custom-event-goals.md):

```tsx title="components/signup-button.tsx"
'use client'

import { track } from '@plausible-analytics/tracker'

export default function SignupButton() {
  return (
    <button onClick={() => track('Signup button click', { props: { plan: 'business' } })}>
      Sign up
    </button>
  )
}
```

See [track custom events](npm-package.md#track-custom-events) for everything the second argument accepts.

## Option 2: Add the script tag

If you prefer the script tag, add your snippet to the `<head>` of your root layout. To copy your snippet, open the **General** section of your [site settings](website-settings.md) and click **Review** next to **Site installation** in the **Tracking** area. With the script tag, optional measurements are controlled in your site settings.

```tsx title="app/layout.tsx"
export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en">
      <head>
        <script async src="https://plausible.io/js/pa-XXXXX.js" />
        <script
          dangerouslySetInnerHTML={{
            __html: `window.plausible=window.plausible||function(){(plausible.q=plausible.q||[]).push(arguments)},plausible.init=plausible.init||function(i){plausible.o=i||{}};
plausible.init()`
          }}
        />
      </head>
      <body>{children}</body>
    </html>
  )
}
```

Your snippet has a different script location than the example above. Use the `https://plausible.io/js/pa-XXXXX.js` URL from your own snippet.

## Run Plausible as a first-party connection

To bypass adblockers, serve Plausible from your own domain. See our [Next.js proxy guide](proxy/guides/nextjs.md) and the [proxy overview](proxy/introduction.md). If you use the NPM package, set `endpoint` in `init` to your proxy URL.

## Using the Pages Router or next-plausible

On the Pages Router, call `init` from a `useEffect` in `pages/_app.tsx`, using the same `initialized` flag as above. Or add the script tag to a custom `pages/_document.tsx`.

[next-plausible](https://github.com/4lejandrito/next-plausible) is a community package built and maintained by [4lejandrito](https://github.com/4lejandrito). We don't maintain it, so check its repository for setup instructions and compatibility with your Next.js version.

## Verify your installation

Open your deployed site and follow an internal link to a second page. In the [realtime dashboard](realtime-dashboard.md), look for both paths under **Top Pages**. Plausible ignores visits on localhost by default. If a page is missing, [check your installation](troubleshoot-integration.md).

## What's next?

- [Create goals](custom-event-goals.md) in your Plausible site settings to match the custom events you track. They won't show in your dashboard until you do
- [Attach custom properties](/custom-props/for-custom-events) to your events to track additional context like plan type
- [Build a funnel](funnel-analysis.md) using your custom events as steps to see where visitors drop off
