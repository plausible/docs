---
displayed_sidebar: someSidebar
title: Adding Plausible to Discourse
sidebar_label: Discourse
description: "Add Plausible Analytics to Discourse via a theme component. Uses hash-based routing support for accurate tracking of forum page views."
---

import CtaBox from '@site/src/components/CtaBox';
import useBaseUrl from '@docusaurus/useBaseUrl';

You can add Plausible Analytics tracking code to your Discourse community by adding a component. Since Discourse uses hash-based routing for the post threads, you should turn on [hash-based routing](hash-based-routing.md) in your snippet on Discourse forums. You may also want to turn on other optional measurements, such as file downloads, in your site settings.

<CtaBox
  headline="Add privacy-first analytics to your Discourse forum"
  link="https://plausible.io/register"
  linkText="Start free trial"
/>

## Step 1: Get your Plausible snippet

We display your snippet during the process of adding a new site to your account. You can also find it in your [site settings](website-settings.md): in the **General** section, click **Review** next to **Site installation** in the **Tracking** area.

## Step 2: Install snippet in Discourse

* Go to Admin > Customize > Appearance > Components in your Discourse admin to create a new component.

* Click 'Install' and then 'Create New +'. Give it a friendly name like 'Plausible Analytics', make sure the Type shows 'Component', and click 'Create'.

* For the 'Include Component...' section, click the 'Add All Themes' button to ensure that this tracker is enabled across all themes. However, you may have themes that you don't want to track (maybe a special theme for Admins) in which case you can use the drop-down to select the specific themes where you want the Plausible script added.

* Then click on the 'Edit CSS/HTML' button. Make sure you're in the 'Common' section (not 'Desktop' or 'Mobile'). Go to the `<head>` section (not the 'header' but the 'head') and paste in your Plausible Analytics script tag from step 1.

* In the snippet, update `plausible.init()` to `plausible.init({ hashBasedRouting: true })`. This allows plausible to track hashed page paths that Discourse uses during navigation.

* Note: If you're using a proxy, see [relevant instructions](/proxy/introduction.md).

* After adding your code, click on the **Save** button at the bottom and go back to the component screen. If it saved properly, you should see the `head` section called out as a 'custom section' under the CSS/HTML header.

Discourse will automatically add a nonce to the script to satisfy the Content Security Policy headers so no further action is necessary for that.

Now you can go to your Discourse community and verify whether Plausible Analytics script has been added and to your Plausible Analytics account to see whether the stats are being tracked. See here [how to verify the integration](troubleshoot-integration.md).

## What's next?

- [Set up goals](goal-conversions.md) to track key actions on your forum such as new topic creation or sign-ups
- [Invite your team](users-roles.md) so moderators and community managers can access the stats directly
- [Create a shared link](shared-links.md) for read-only dashboard access without requiring a Plausible account
