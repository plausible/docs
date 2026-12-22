---
title: Enable two-factor authentication (2FA)
description: "How to enable two-factor authentication (2FA) on your Plausible Analytics account using an authenticator app for an extra layer of login security."
---

import useBaseUrl from '@docusaurus/useBaseUrl';

Two-factor authentication (2FA) is an extra layer of security for your Plausible Analytics account designed to ensure that you're the only one who can access your account even if your password gets stolen. With 2FA enabled, when you log in to your Plausible account on a new device for the first time, you need both your account password and the verification code that's displayed on your trusted devices.

To enable the 2FA on your Plausible account, you are required to insert the security code provided by your authenticator app. There are numerous third-party authenticator apps available including Ente ([Android](https://play.google.com/store/apps/details?id=io.ente.auth) and [iOS](https://apps.apple.com/us/app/ente-authenticator/id6444121398)), some operating systems offer built-in options and many password managers including [Bitwarden](https://bitwarden.com) also support 2FA functionality.

## How to enable 2FA

* Log in to your Plausible Analytics account and in the top right menu, click on your account name and choose **Account settings** to enter your account settings.
* In the **Security** section, find “**Two-Factor Authentication (2FA)**” and click on the “**Enable 2FA**” button.

* Link your Plausible account to your authenticator app by scanning the QR code or pasting the code manually. Then click on the “**Proceed**” button.
* Enter the verification code from your authenticator application and click on the “**Verify**” button.
<div class="browser screenshot-padded" style={{maxWidth: '480px'}}><img alt="Plausible two-factor authentication (2FA) setup asking for the code from the authenticator application" src={useBaseUrl('img/plausible-2fa-verification-code.webp')} width="560" height="449" loading="lazy" decoding="async" /></div>
* Store the recovery codes somewhere safe. You can log in to your Plausible account with a recovery code if you lose access to your authenticator application or your trusted device. Then click on the “**Finish**” button to complete the 2FA setup.
<div class="browser screenshot-padded" style={{maxWidth: '480px'}}><img alt="Plausible 2FA recovery codes with the Print Codes, Copy to Clipboard and Finish buttons" src={useBaseUrl('img/plausible-2fa-recovery-codes.webp')} width="560" height="578" loading="lazy" decoding="async" /></div>

## Require all team members to enable 2FA

To improve your account security, you can require all your team members to enable two-factor authentication (2FA):

* First, set up a team if you haven’t already. Here’s [how to create one](users-roles.md).
* In the top-right menu, click your account name, select the team you want to manage, then open **Team settings**.
* In the **General** section of **Team settings**, you’ll find the **Enforce Two-Factor Authentication (2FA)** option.
* Click **Enforce 2FA** to make it mandatory for all team members.
<div class="browser screenshot-padded"><img alt="Plausible Team settings with the Enforce Two-Factor Authentication (2FA) section and Enforce 2FA button" src={useBaseUrl('img/plausible-2fa-enforce-team.webp')} width="1112" height="889" loading="lazy" decoding="async" /></div>
* Confirm by clicking **Enforce 2FA** again. All members, including you, will need to set up 2FA before they can access the team sites.
* To remove the requirement later, click **Stop enforcing 2FA** and confirm with your password.

Team members who don't have 2FA yet get an email asking them to set it up. The next time they open the team's sites, they're taken to the 2FA setup and can't skip it. They keep access to their account and to any other teams they belong to.

## How to generate new recovery codes

Have you lost your recovery codes? You can generate new codes at any time. You can use a recovery code to log in to your Plausible account if you lose access to your authenticator app or your trusted device.

* In your Plausible account settings **Security** section, find “**Two-Factor Authentication (2FA)**” and click the “**Generate new**” link.
<div class="browser screenshot-padded"><img alt="Generate new recovery codes link under Two-Factor Authentication (2FA) in the Plausible Security settings" src={useBaseUrl('img/plausible-2fa-generate-recovery-codes.webp')} width="1112" height="1327" loading="lazy" decoding="async" /></div>
* Confirm your account password and click the “**Generate new codes**” button.
* Store your new recovery codes somewhere safe and click the “**Finish**” button to complete the process. 

Note that when you generate new recovery codes, your old recovery codes will become invalid.

## How to disable 2FA

* In your Plausible account settings **Security** section, find “**Two-Factor Authentication (2FA)**” and click on the “**Disable 2FA**” button (also visible in the screenshot above).
* Then enter your account password and click the “**Disable 2FA**” button to complete the process.

Note that once you turn off the 2FA, verification codes from the authenticator application and saved recovery codes will become invalid.

## Lost or stolen trusted device?

If you lose your trusted device or otherwise can’t get codes from your authenticator app, you can use recovery codes you previously saved to sign in to your Plausible account. Each recovery code works once.

If you've lost both your trusted device and your recovery codes, [contact us](https://plausible.io/contact) from the email address you use to log in. Once we've confirmed the account is yours, we can turn off 2FA so you can log in with your password and set it up again.

Plausible Analytics also offers a security feature that allows you to remotely log out of your account on other devices via your account settings. [Here's how](login-management.md).
