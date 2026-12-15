---
title: Billing FAQ
description: "Common billing questions for Plausible Analytics. Pageview-based pricing, no per-seat fees. 30-day free trial, no credit card required."
---

<head>
  <script type="application/ld+json">{`
    {
      "@context": "https://schema.org",
      "@type": "FAQPage",
      "mainEntity": [
        {
          "@type": "Question",
          "name": "Is billing based per account or per website?",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "Billing is based on total usage across all the sites in a team. Each team has its own subscription and is billed separately."
          }
        },
        {
          "@type": "Question",
          "name": "What happens if I exceed my pageview limit?",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "A single month over your limit requires no action. If usage exceeds your tier for two consecutive months, you will be notified to upgrade. Even while dashboards are temporarily locked, stats continue to be collected in the background."
          }
        },
        {
          "@type": "Question",
          "name": "What payment methods does Plausible accept?",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "Plausible accepts credit and debit cards, PayPal, Apple Pay and Google Pay. All payment processing is handled by Paddle. Larger annual plans can also be paid by invoice and bank transfer on request. Cryptocurrency is not accepted. Paddle automatically emails you an invoice after every payment."
          }
        },
        {
          "@type": "Question",
          "name": "How do I get an invoice?",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "Paddle emails an invoice automatically after each payment. You can also open past invoices from the Subscription section of your settings and use your browser's Print command to save them as PDFs."
          }
        },
        {
          "@type": "Question",
          "name": "How do I add my VAT number?",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "Click 'Add VAT number' on the second step of checkout where you enter your payment details. If you missed this step, open your most recent Paddle invoice and click 'Add address and VAT Number'. Once Paddle accepts a valid VAT number, no VAT is charged on future payments. UK businesses are the exception: Paddle still charges UK VAT, which you can reclaim on your VAT return."
          }
        },
        {
          "@type": "Question",
          "name": "Why did my payment fail?",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "Common causes include wrong or expired card details, a billing address mismatch, an incomplete 3DS authorization, insufficient funds, or a card blocked for online transactions. Ad blockers and privacy browser extensions can also interfere with the payment form. A failed renewal is retried automatically 3, 5 and 7 days after the first failure, and you keep access to your stats in the meantime."
          }
        }
      ]
    }
  `}</script>
</head>

import useBaseUrl from '@docusaurus/useBaseUrl';
import CtaBox from '@site/src/components/CtaBox';

## Is the billing based per account or per website?

Billing is based on total usage across all the sites in a team. Each team has its own subscription and is billed separately. Check your usage numbers at any time in the **Subscription** section of your settings. For details on how usage is calculated, see [Choose the right subscription](subscription-plans.md). Traffic you block with [Shields](excluding.md) (by IP address, country, page or hostname) isn't recorded and doesn't count towards your usage.

## Can I manage multiple clients with separate billing for each?

Yes. You can create a separate team for each client, add their sites to the respective team and invite the client to their own team. When you create the team, choose **Start with an empty team** if you're asked, so your own sites and subscription stay where they are ([how to create a team](users-roles.md#creating-a-new-team)). Each team has its own subscription and billing, so each client can be billed independently. You can be a member of multiple teams using a single Plausible login and switch between them from the menu in the top right of your account. See [Teams and roles](users-roles.md) for details.

## Where can I find vendor details and purchasing documents?

See our [Purchasing and vendor information](https://plausible.io/procurement) page for Plausible company details, Paddle payment-recipient information, tax documents and our standard purchasing process.

## How do I get an invoice?

Paddle (our payment processor) emails you an invoice automatically after each payment. You can also open past invoices from the **Subscription** section of your settings. Paddle opens each invoice in a browser tab, so use your browser's **Print** command and select **Save as PDF** to save a copy. See [View and save your invoices](download-invoices.md).

The invoice email goes to your Paddle email address, which may differ from your Plausible login email. To change it, [contact us](https://plausible.io/contact) with your current and desired invoice email.

## What payment methods do you accept?

Credit/debit card, PayPal, Apple Pay and Google Pay. All payment processing is handled by Paddle. Larger annual plans can also be paid by invoice and bank transfer on request. We're not able to accept cryptocurrency.

Paddle automatically emails you an invoice after every payment. Our [purchasing and vendor information](https://plausible.io/procurement) page covers company details and purchasing documents.

If paying via PayPal, make sure a valid card is linked to your PayPal account. Paddle requires this for recurring subscriptions.

## How do I add my VAT number?

If you're purchasing on behalf of a business, click **Add VAT number** on the second step of the checkout, where you also add your payment details. Paddle handles all sales tax calculations and will apply the correct rate based on your details.

<img class="border" alt="Add VAT number at checkout" src={useBaseUrl('img/v2/add-vat-number-during-checkout.webp')} />

If you missed this step, open your most recent Paddle invoice and click **Add address & VAT Number**. Once Paddle accepts a valid VAT number, no VAT is charged on future payments. UK businesses are the exception: Paddle still charges UK VAT, which you can reclaim on your VAT return. Other invoices that were already issued stay as they were. [More on Paddle's VAT handling →](https://paddle.com/support/which-countries-does-paddle-charge-vat-for/)

Paddle checks EU VAT numbers against the EU's [VIES database](https://ec.europa.eu/taxation_customs/vies/). If your number shows as invalid, check it there first: a number that isn't registered in VIES for trade between EU countries can't be accepted, even when it's valid in your own country.

## How do I get a US sales tax exemption?

Paddle, our reseller and merchant of record, handles sales tax. If your organization is exempt from US sales tax, email your state exemption certificate to Paddle at [assist@paddle.com](mailto:assist@paddle.com). Paddle reviews it and, once it accepts the certificate, refunds the sales tax charged and stops charging it on future payments. If you send the certificate to us instead, we forward it to Paddle.

## How do I change my VAT number?

Paddle does not allow editing the VAT number on an existing subscription. To update it, cancel your subscription in the **Subscription** section of your settings a day or two before your next renewal, then subscribe again right away from the same Plausible account with the correct VAT details. All your Plausible data, sites and settings stay unchanged during this process. Your settings then list the invoices of the new subscription only, so keep Paddle's invoice emails for the earlier payments.

## How do I change my billing address?

Open any invoice and click **Edit business address** to update your street address, city or postal code.

## How do I change the country on my subscription?

Paddle does not allow changing the country on an existing subscription due to tax regulations. To switch countries, cancel your subscription in the **Subscription** section of your settings a day or two before your next renewal, then subscribe again right away from the same Plausible account with the new country. All your Plausible data, sites and settings stay unchanged during this process. Your settings then list the invoices of the new subscription only, so keep Paddle's invoice emails for the earlier payments.

## What happens if I exceed my pageview limit?

No surprise fees. An occasional traffic spike won't trigger extra charges or stop your stats from being counted. A single month over your limit requires no action. If traffic drops back within your tier the following month, nothing happens.

You'll see an early notice in the **Subscription** section of your settings when you exceed your monthly pageview limit, even before the month ends, or if you exceeded it in the previous month. This is a heads-up so you can plan ahead if higher traffic continues. A single month over your limit still requires no upgrade.

If usage exceeds your tier for **two consecutive months**, we'll notify you to upgrade. The change is pro-rated so you only pay the difference. If you don't upgrade within a week, your dashboards are temporarily locked. Even while locked, stats continue to be collected in the background and you still have access to your site, team and account settings. Dashboards are automatically unlocked at the start of the next billing cycle if your usage drops back within limits. You can also unlock them at any time by upgrading to the appropriate tier.

If the spike is temporary, you can upgrade to restore access and downgrade again when traffic drops. Downgrades are pro-rated too, so you won't lose out. You're never locked into a higher plan when your usage no longer requires it. This works the same way on both monthly and yearly billing.

If the spike was caused by bot traffic, see [what to do about bot traffic](bot-traffic-filtering.md#5-contact-us-if-the-pattern-continues). See [Choose the right subscription](subscription-plans.md#traffic-spikes-and-overages) for the full details.

## My traffic spiked temporarily. Do I need to upgrade?

A single month over your limit requires no action. If usage drops back within your tier the following month, nothing happens.

If you've been asked to upgrade after two consecutive months above your tier, you have two options. If your traffic has already returned to normal, do nothing: your dashboard will automatically unlock at the start of your next billing cycle. If you need access restored now, upgrade to the appropriate tier and downgrade again once traffic drops. Downgrades are pro-rated, so any unused credit carries forward.

## Why is my renewal higher than my plan price?

If a renewal looks higher than the price of your plan, the difference is usually the VAT that Paddle adds based on your billing details. Your plan price stays the same. If you're purchasing on behalf of a business, see [How do I add my VAT number?](#how-do-i-add-my-vat-number).

## How does pro-rating work when I upgrade?

Paddle calculates a pro-rated charge based on what you've already paid and the time remaining on your current billing cycle. You only pay the difference.

## How does it work when I downgrade?

If you downgrade to a lower tier, the unused portion of your current billing period is added as a credit to your account. This credit is applied automatically to future payments until it's used up.

## How long does a refund take?

Refunds are processed by Paddle and can take a few business days to show on your card. Paddle can refund payments up to 120 days old for card payments and up to 179 days old for PayPal.

## Why does my subscription say Enterprise?

If we set up a custom plan for you, for example to raise your site or team member limit, it's shown as **Enterprise** in the **Subscription** section of your settings. A Business plan with more [sites](subscription-plans.md#need-more-than-10-sites) or [team members](subscription-plans.md#need-more-than-10-team-members) shows as Enterprise too, but keeps the Business features and price plus the higher limit.

It includes the limits and features we set up for you. Enterprise-only features such as SSO are included only if they were added to your plan. See [Enterprise-only features](subscription-plans.md#enterprise-only-features), and [contact us](https://plausible.io/contact) if you'd like to add them.

## How do I update my payment method?

In your settings, go to the **Subscription** section under **Team**. Under **Current plan**, click **Billing details**.

<div class="browser screenshot-padded">
<img alt="Plausible subscription settings with the Billing details button under Current plan" src={useBaseUrl('img/plausible-subscription-current-plan.webp')} width="1112" height="319" loading="lazy" decoding="async" />
</div>

## Why did my payment fail?

**Failed renewals are retried automatically**

If a renewal payment fails, Paddle retries it 3, 5 and 7 days after the first failure. You keep full access to your stats in the meantime. To pay right away, update your card under **Billing details** in the **Subscription** section of your settings and Paddle charges it again. If all the retries fail, your subscription is paused and your dashboards are locked until you update your payment details.

**Bank approval but no subscription**

If your bank shows the payment as approved but no subscription was created, no charge was taken. The approval is a temporary hold that your bank releases. Check the causes below and try again.

**Wrong or expired card details**

Double-check that the card number, expiry date and CVV are entered correctly and that the card hasn't expired.

**Billing address mismatch**

The address you enter at checkout must match what's on file with your card issuer. Even a small difference can cause the payment to fail.

**3DS authorization not completed**

If your card details are correct but your bank declined the payment, the most likely cause is a missing 3DS (3D Secure) authorization. On the first payment of a recurring subscription, most banks require you to explicitly approve the charge via your banking app or a one-time code. If this authorization isn't completed within a few minutes, the bank declines the payment. This only applies to the first payment. Subsequent renewals don't require it.

**Insufficient funds or spending limits**

Make sure the card has enough balance to cover the charge. Some cards also have daily or monthly spending limits that can cause a decline even when funds are available.

**Card blocked for online or international transactions**

Some banks disable online or international payments by default. Check your banking app or contact your bank to confirm these are enabled.

**Prepaid cards**

Paddle does not support prepaid cards for recurring subscriptions. Use a regular credit or debit card instead.

**Payment flagged by fraud prevention**

Paddle's fraud protection may block a payment if it detects suspicious patterns. Common triggers include inconsistencies between your location, the card's issuing country and the billing address, or multiple payment attempts across different countries or IP addresses. If you're browsing with a VPN active, your IP location may not match your billing details and trigger a block. Try disabling your VPN before retrying.

**Too many failed attempts**

After several declined attempts, your bank or Paddle may temporarily block further payment attempts on that card. If this happens, wait before retrying or use a different payment method.

**Browser extensions**

Ad blockers and privacy extensions can interfere with the payment form. Try disabling them or completing the checkout in a different browser.

**What to try**

- Review all card details and make sure they're correct, including the billing address
- Check your banking app for any pending 3DS approval and complete it
- Confirm your bank hasn't blocked online or international transactions
- Disable any VPN or browser extensions before attempting payment
- If your card details are correct and no 3DS prompt was issued, try subscribing using a different email address

**Change plan button missing on an Enterprise plan**

If you're on a custom (**Enterprise**) plan, the **Change plan** button is hidden in the **Subscription** section while a payment is past due or your subscription is paused. Update your payment method under **Billing details** so Paddle can charge your card again. Once the payment goes through, the **Change plan** button is back.

Have a billing question not covered here? [Contact us](https://plausible.io/contact).

<CtaBox
  headline="Not yet subscribed? 30 days free, no credit card required"
  link="https://plausible.io/register"
  linkText="Start free trial"
/>
