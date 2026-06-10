# ITCubed Azure Access Onboarding

This page lets you grant [ITCubed](https://www.itcubed.com) secure, transparent access to your Azure environment in about two minutes, using [Azure Lighthouse](https://learn.microsoft.com/en-us/azure/lighthouse/overview), Microsoft's standard for managed service provider access.

## Why this approach

- **No shared passwords and no accounts created in your environment.** ITCubed engineers use their own company identities, protected by our MFA and conditional access policies.
- **Individual accountability.** Every action shows the specific ITCubed engineer's name in your Azure activity logs.
- **Least privilege.** The standard grant is read-only. Where change work is part of your agreement, write access is just-in-time only: activated when needed, MFA-gated, and expiring automatically within 8 hours.
- **You stay in control.** The access is visible in your Azure portal under Service providers, and you can remove it yourself at any time, instantly, no call required.

## Choose your access level

Your ITCubed contact will tell you which option applies to your agreement.

### Option 1: Discovery (read-only)

For assessments, security monitoring, and cost reviews. Grants ITCubed read-only roles: Reader, Cost Management Reader, Security Reader, Log Analytics Reader, and Microsoft Sentinel Reader. No write access of any kind.

[![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2FITCubed%2Flighthouse-onboarding%2Fmain%2Ftemplates%2Fdiscovery-delegation.json)

### Option 2: Managed Services (read-only plus just-in-time write)

Everything in Discovery, plus an eligible Contributor role for ITCubed's managed services engineers. "Eligible" means no standing write access: an engineer must activate it for a specific task, with Azure MFA, and it expires automatically (8 hours maximum).

[![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2FITCubed%2Flighthouse-onboarding%2Fmain%2Ftemplates%2Fmanaged-delegation.json)

## How to accept (2 minutes)

1. Click the button for your access level. Sign into the Azure portal with an account that holds the **Owner** role on the subscription.
2. The deployment form opens pre-filled. Select the **subscription** you are granting access to and set Region to **East US** (a metadata field only; nothing is deployed to a region).
3. Click **Review + create**, then **Create**.

If you have more than one subscription, repeat for each. Within a few minutes the delegation appears in your portal under **Service providers**, named for the option you chose.

## Reviewing and removing access

- **Review:** Azure portal, search "Service providers". You will see the ITCubed offer, the exact roles granted, and the identities they apply to.
- **Remove:** same page, delete the delegation. Removal is immediate and complete.

## What this does NOT do

- It does not give ITCubed access to your Microsoft 365, email, or user accounts (that is managed separately and with your explicit approval through Microsoft Partner Center).
- It does not let ITCubed change these permissions later. Any change to the role set requires you to approve a new deployment.
- It does not share any credentials in either direction.

## Questions

Reach your ITCubed contact directly, or visit [https://www.itcubed.com](https://www.itcubed.com).
