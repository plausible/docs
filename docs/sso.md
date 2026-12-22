---
title: Single Sign-On (SSO)
description: "How SSO works with Plausible Analytics. Supports SAML 2.0 and identity providers including Google Workspace, Okta and Microsoft Entra ID. Enterprise plan only."
---

import useBaseUrl from '@docusaurus/useBaseUrl';
import PlanFeatureNote from '@site/src/components/PlanFeatureNote';

<PlanFeatureNote feature="sso" plan="enterprise" label="SSO" />

Your team can sign in to Plausible Analytics using single sign-on (SSO). This removes the need for manual account creation, simplifies access management and gives you more control over who can log in.

SSO works by logging in through an identity provider (IdP). We support the SAML 2.0 protocol, which is compatible with most IdPs including Google Workspace, Okta and Microsoft Entra ID (Azure AD).

User accounts are provisioned just-in-time. As long as the IdP session is active and the email matches, users can log in to Plausible automatically.

:::tip What is SAML?
**Security Assertion Markup Language (SAML)** is an XML-based protocol for secure exchange of information between an authority (Identity Provider or IdP) and a consumer (Service Provider or SP - in this case, Plausible).
:::

## How it Works

Once SSO is configured and your users have valid identities with your chosen identity provider, they can log in using a dedicated SSO login form.

<div class="browser screenshot-padded">
<img alt="Plausible Single Sign-On login form with an email field and Sign in button" src={useBaseUrl('img/plausible-sso-login-form.webp')} width="1100" height="680" loading="lazy" decoding="async" />
</div>

After entering the email, they are redirected to identity provider's portal. The provider validates their identity if they haven't logged in there yet or uses an already validated identity from an existing session. The identity information (email, name) is then securely sent back to Plausible. At that point, their account is automatically created in Plausible. No manual setup needed.

### Provisioning

When someone logs in through SSO, we will first check if there's an existing team member with a matching email address and SSO configuration. If a match is found, they're logged in as that user. If not, a new user would be created automatically and added to the team whose configured SSO domain matches the email’s domain.

By default, new members are assigned the Viewer role, but you can change it as needed.

SSO users count towards your team member limit, so new users can't be added while the team is at its limit.

A user signing in through SSO can only belong to one team. Team assignment is based on the domain in their email address. Each SSO domain must be unique: a single domain can't be linked to more than one team at once.

You can read more about domains at [SSO Domains](#sso-domains).

### Security

When you configure SSO for your team for the first time, existing members can still log in using their email and password. However, once a member signs in via your identity provider, their account becomes SSO-only: they can no longer use standard login credentials.

Standard and SSO users can coexist on the same team as long as the "Force Single Sign-On" option is disabled.

Once "Force Single Sign-On" is enabled, only SSO users are allowed to access the team. If there are still standard users among members, they are locked out of the team until they provision their account through identity provider.

There's an exception made for team Owners who retain the ability to log in using email and password, even after using SSO. This is to allow for troubleshooting issues with SSO configuration or a malfunctioning identity provider. 

To enable "Force SSO," Owners must first activate two-factor authentication (2FA) for added security.

By not enforcing SSO immediately, you can safely transition your team without causing disruption.

### Other

- **Changing name and email of your SSO account**: The name and email address can only be updated via identity provider.
- **SSO initiated from IdP**: Identity providers often support starting login directly from their portal. While this is sometimes convenient, we explicitly do not support it for security reasons. Users must always start logging in from Plausible's login form.
- **"Session expired." when logging in**: More than 10 minutes passed at the identity provider before returning to Plausible. Signing in again fixes it.
- **Removed or deprovisioned SSO users**: They can log in with their email and password by using **Forgot password** on the login page to set a new password.

## Configuring SSO

Before starting configuration, make sure you have created a team and subscribed it to a plan with SSO enabled.

The configuration process consists of four major stages:

1. [Initiating SSO Setup in Plausible](#initiating-sso-setup-in-plausible)
2. [Configuring SAML SSO in Identity Provider](#configuring-saml-sso-in-identity-provider)
3. [Finishing SAML SSO Setup in Plausible](#finishing-saml-sso-setup-in-plausible)
4. [Enabling SSO Enforcement](#enabling-sso-enforcement)

### Initiating SSO Setup in Plausible

- Go to the **Configuration** section of **Single Sign-On** under **Team settings**.

  <div class="browser screenshot-padded">
  <img alt="Plausible Single Sign-On settings with Start Configuring SSO" src={useBaseUrl('img/plausible-sso-start-configuration.webp')} width="811" height="234" loading="lazy" decoding="async" />
  </div>
- Click the **Start Configuring SSO** button.

- Open identity provider's administrative dashboard and follow further instructions. 

### Configuring SAML SSO in Identity Provider

The configuration procedure varies significantly from provider to provider. We provide instructions for the most commonly used identity providers below.

When setting up SAML SSO for any other identity provider, please keep the following in mind:

- The `NameID` attribute must be a persistent and unique value that **does not change** between user sessions. This value identifies the user. This is the default for most identity provider services. For self-hosted IdP instances, you have to ensure it's configured properly.
- **ACS URL / Single Sign-On URL / Reply URL**: Enter the URL you have obtained in the previous stage. This URL is unique to your workspace and is an entry point for accepting identity information obtained from identity provider. Some identity providers also call it **Consumer URL**.
- **Entity ID / Issuer / Identifier**: Enter the ID you have obtained in the previous stage. This is a unique value identifying your team. Some identity providers also call it **Audience** or **SP Entity ID**
- **Service provider metadata**: Plausible doesn't publish a metadata URL or XML file. Enter the ACS URL and Entity ID above by hand.
- **Relay State**: Leave it empty. Plausible sets the relay state itself for each login, since logins always start from Plausible's login form.
- **Attributes**: Some identity providers also expose them under **Attributes & Claims** or **Attributes Statements**. Make sure you have created and properly mapped following attributes in your identity provider:
  - `email`
  - at least one of `first_name` or `last_name`

Step-by-step instructions for commonly used identity providers:

- [Google Workspaces](sso-google-workspaces)
- [Okta](sso-okta)
- [Microsoft Entra (Azure)](sso-ms-entra)

### Finishing SAML SSO Setup in Plausible

- Go back to **Configuration** section of **Single Sign-On** under **Team settings** and click **Start Configuring**.

  <div class="browser screenshot-padded">
  <img alt="Plausible SAML service-provider settings with ACS URL, Entity ID and required identity attributes" src={useBaseUrl('img/plausible-sso-service-provider-settings.webp')} width="811" height="570" loading="lazy" decoding="async" />
  </div>

- Enter your identity provider's **SSO URL / Sign-on URL / Login URL**, **Entity ID / Issuer / Identifier**, and **Signing Certificate in PEM format**, then click **Save**. Use the values from your provider, not the example values in the screenshot.

  <div class="browser screenshot-padded">
  <img alt="Plausible SSO form for the identity provider's sign-on URL, Entity ID and PEM signing certificate" src={useBaseUrl('img/plausible-sso-identity-provider-settings.webp')} width="811" height="602" loading="lazy" decoding="async" />
  </div>

  :::tip Make sure to not mix up the inputs!
  It's pretty common for **SSO URL / Sign-on URL / Login URL** and **Entity ID / Issuer Identifier** to contain very similar URLs. It's easy to mistake one for the other. This can result in weird behaviour when trying to log in via SSO login form, like browser downloading a file instead of redirecting to identity provider's portal.
  :::

- Enter domain name used in email addresses of identities that should be allowed to log in to this team through SSO and click **Add Domain**.

  <div class="browser screenshot-padded">
  <img alt="Plausible SSO form for adding an email domain" src={useBaseUrl('img/plausible-sso-add-domain.webp')} width="811" height="320" loading="lazy" decoding="async" />
  </div>

- Verify ownership of the domain by adding the displayed DNS TXT record, publishing the verification file or route, or adding the HTML meta tag. Use the verification value shown for your domain. After publishing the record or page change, click **Continue**.

  <div class="browser screenshot-padded">
  <img alt="Plausible SSO domain ownership verification using DNS, a file or an HTML meta tag" src={useBaseUrl('img/plausible-sso-verify-domain.webp')} width="811" height="685" loading="lazy" decoding="async" />
  </div>

- Scroll to **SSO Domains** and wait until **Status** changes to "verified".

  :::tip Validation taking too long?
  You can click **Cancel** at any time and then click **Verify**, optionally review verification instructions and then kick off verification again by clicking **Run Verification Now**
  :::

- Once the verification succeeds, the domain is marked as verified.

  <div class="browser screenshot-padded">
  <img alt="Plausible SSO domains table showing verified and pending sample domains" src={useBaseUrl('img/plausible-sso-domain-statuses.webp')} width="811" height="372" loading="lazy" decoding="async" />
  </div>

From that point on, SSO should be fully functional and it should be possible to log in using an identity email configured at identity provider.

<div class="browser screenshot-padded">
<img alt="Plausible email-and-password login form with a separate Continue with SSO link for Single Sign-On accounts" src={useBaseUrl('img/plausible-login-continue-with-sso.webp')} width="1100" height="680" loading="lazy" decoding="async" />
</div>

### Enabling SSO Enforcement

While this step is not strictly necessary to use SSO, it's important for ensuring only members provisioned through identity provider have access to the team.

SSO enforcement can be enabled from **SSO Policy** section of SSO configuration.

There are conditions that have to be met before "Force Single Sign-On" can be enabled though.

- At least one SSO domain must be verified
- At least one user must have successfully logged in through identity provider
- All Owners must have 2FA enabled

:::tip What if not all Owners can enable 2FA at the time of setup?
It might happen in a team with multiple Owners that some of them might be away and not able to enable 2FA right away. One way to resolve this is temporarily changing their role to **Admin**. Once they are back, they can log in through identity provider, enable 2FA and ask to have their role changed back to **Owner**.
:::

If any of those conditions are not met, the switch is disabled and the reason is outlined once you hover over it.

<div class="browser screenshot-padded">
<img alt="Disabled Force Single Sign-On switch explaining that all Owners must enable 2FA" src={useBaseUrl('img/plausible-sso-policy-requirements.webp')} width="811" height="446" loading="lazy" decoding="async" />
</div>

Once all conditions are met and you enable enforcement, logging in through identity provider will be the only way to access the team.

:::tip Owners can still use standard login in case of emergency
Providing this fallback is important to provide a way to resolve issues with misconfigured or malfunctioning identity provider. Please note, however, that Owners must still log in at least once through identity provider in order to access the team with **Force Single Sign-On** enabled.
:::

## SSO Domains

Before it's possible to log in through SSO, you need to add at least one domain and verify its ownership using one of the three available methods. SSO will not work until a domain is added and verified, even if SAML is fully configured.

When someone tries to log in via SSO, Plausible checks the domain part of their email address (the part after the “@”) against your configured domains. If a match is found, the user is redirected to the appropriate identity provider for authentication.

The ownership of every added domain must be verified using one of three methods:

- [Adding a TXT DNS record](#dns-record-verification) to the root domain
- [Publishing a file or exposing a route](#file-or-route-verification) from the web page under the domain
- [Adding a META HTML tag](#meta-tag-verification) to the web page under the domain

<div class="browser screenshot-padded">
<img alt="Plausible SSO domain verification instructions with Run Verification Now" src={useBaseUrl('img/plausible-sso-retry-verification.webp')} width="811" height="685" loading="lazy" decoding="async" />
</div>

Once started, the verification process is retried in the background over the following hours until it succeeds. Once it's verified or fails after too many attempts, you will be notified by email. Verification can be immediately retried by canceling the running process and kicking off verification again.

<div class="browser screenshot-padded">
<img alt="Plausible SSO domains table with Cancel for an ongoing verification" src={useBaseUrl('img/plausible-sso-cancel-verification.webp')} width="811" height="372" loading="lazy" decoding="async" />
</div>

### DNS Record Verification

A DNS record of type TXT must be configured for the root domain with `plausible-sso-verification=<domain identifier>` for content. DNS record update takes some time and verification might have to be retried a couple times before it succeeds.

The record is only checked during the verification process itself. Once the domain is verified, we don't check the record again, so you're free to remove it. Leaving it in place is harmless and means the domain can be re-verified without touching DNS again if you ever remove and re-add it. The same applies to the file, route and META tag verification methods below.

### File or Route Verification

You have to either upload a file named `plausible-sso-verification` to the public root folder of the web page under the verified domain or expose a route at `https://<domain>/plausible-sso-verification` with `<domain identifier>` as its only content. The verification should be immediate unless there's aggressive web service caching involved.

### META Tag Verification

You have to put `<meta name="plausible-sso-verification" content="<domain identifier>">` in the HEAD section of the web page under the domain. The verification should be immediate unless there's aggressive web service caching involved.

## SSO Policy

SSO policy can be configured from **Configuration** section of **Single Sign-On** under **Team settings**.

<div class="browser screenshot-padded">
<img alt="Plausible SSO policy controls for enforcement, default role and session timeout" src={useBaseUrl('img/plausible-sso-policy.webp')} width="811" height="446" loading="lazy" decoding="async" />
</div>

Following settings are available:

- **Force Single Sign-On**: Whether to restrict access to the team only for users logging in through SSO. You can read more about it at [Enabling SSO Enforcement](#enabling-sso-enforcement). Disabled by default.
- **Default role**: The team role assigned to members who log in through SSO for the first time and don't have a Plausible account yet. Default is **Viewer**.
- **Session timeout (minutes)**: Session timeout for users logged in through SSO. Maximum is 12 hours. Default is 360 minutes (6 hours).

:::tip Session timeouts in Plausible and in identity provider are different things
SSO account session timeout in Plausible is always counted relative to the time of last login, not user activity. Unlike standard accounts, simply staying active won’t extend the session. However, this doesn’t mean users need to manually log in again when the session expires. When the timeout is reached, Plausible automatically redirects to your identity provider. If the user's session is still valid there, they’re seamlessly returned to Plausible, right back to the last page they visited. Plausible's session timeout is typically shorter than the one configured at your identity provider. This helps keep user access in sync. For example, if a user's identity is removed at the provider level, their Plausible session will expire shortly after, limiting unauthorized access.
:::

## Team Management

- Team members who have already provisioned their accounts through SSO are distinctly labeled as such on members list under **Team settings**

<div class="browser screenshot-padded">
<img alt="Plausible team members with an SSO label beside a provisioned member" src={useBaseUrl('img/plausible-sso-team-members.webp')} width="811" height="302" loading="lazy" decoding="async" />
</div>

- All team members' active SSO sessions can be viewed and optionally logged out in **Sessions** section of **Single Sign-On** under **Team settings**

<div class="browser screenshot-padded">
<img alt="Plausible SSO session management showing a sample user and device" src={useBaseUrl('img/plausible-sso-sessions.webp')} width="811" height="227" loading="lazy" decoding="async" />
</div>
