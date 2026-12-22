---
title: Transfer ownership of a site
description: "How to transfer a site in Plausible Analytics to another user or team. Useful for agencies handing off client sites after setup is complete."
---

import useBaseUrl from '@docusaurus/useBaseUrl';

Plausible allows you to transfer ownership of a site to a different user or to a [team](users-roles.md) you're part of.

<div class="browser screenshot-padded">
<img alt="Plausible site settings Danger zone with the Transfer site destinations and Send transfer request button" src={useBaseUrl('img/plausible-transfer-site.webp')} width="1104" height="707" loading="lazy" decoding="async" />
</div>

This is useful for consultants and agencies working with clients. You set up the site, add custom events, email reports, traffic spike notifications and so on. When your job is done, you transfer ownership to your client.

A site keeps all its stats when you transfer or move it. Note that subscriptions are not transferred with the site. The new owner is responsible for having an active [Plausible subscription](subscription-plans.md). Once transferred, the site counts toward the limits of whichever account or team becomes the new owner.

:::tip Is the current owner unavailable or leaving the organization?
See [Recover access when an owner is unavailable](transfer-account-ownership.md) for guidance on team access and account recovery.
:::

## Before you transfer

- Finish setup first: goals, email reports, spike notifications, funnels. The client becomes the owner and controls settings after the transfer.
- Make sure the recipient already has a Plausible account. You'll need their email address to initiate the transfer.
- Let the client know. They'll receive an email invitation and have 48 hours to accept. If they don't have an active subscription that fits the usage, they'll be guided to subscribe before the transfer completes.
- You'll keep Guest Editor access after the transfer by default, unless the recipient accepts without members. They can change your role or remove you at any time.

## Transfer to a different user

1. Go to [site settings](website-settings.md) for the site you want to transfer
2. Click **Danger zone** in the left sidebar
3. Under **Transfer site**, select **Another Plausible account** and enter the recipient's email address
4. Click **Send transfer request**

The recipient will get an email notification. They need to log in (or register for a Plausible account) and accept the request within 48 hours. If they don't have an active subscription, they'll need to upgrade before accepting.

After the transfer, you keep **Guest Editor** access to the site. The new owner can [change your role or remove your access](users-roles.md) at any time.

### If accepting goes over your team member limit

Everyone with access to the site, including the previous owner, moves with it and counts toward the new owner's [team member limit](users-roles.md#how-the-team-member-limit-is-counted). If that's the only limit the transfer goes over, click the arrow on **Accept** and choose **Accept without members**. The site joins your account on its own, and nobody else keeps access. To bring them along, choose **Upgrade to accept** instead.

## Transfer to a team

1. Go to [site settings](website-settings.md) for the site you want to transfer
2. Click **Danger zone** in the left sidebar
3. Under **Transfer site**, select **Team** and choose a destination from the dropdown. Only teams you belong to are listed.
4. Click **Move site**

The destination team must have an active subscription with a plan that supports the transfer.

## Transfer a site from a team to your personal sites

If a site is currently part of a team but you want it to appear under **My personal sites**, you can transfer the ownership to yourself.

1. Go to [site settings](website-settings.md) for the site you want to move
2. Click **Danger zone** in the left sidebar
3. Under **Transfer site**, select **My personal sites** 
4. Click **Move site**

The site moves immediately to your **My personal sites** section. Your personal account must have an active subscription that supports the additional site.