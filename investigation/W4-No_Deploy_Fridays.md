# Pre-production Deployment Review: Azure Function App

## Executive Summary

This review assessed a new Azure Function App deployed by an intern into a lab resource group in the Mad Hat Labs training tenant, before its promotion to production. Using Reader access, I compared it against an existing healthy production service in the shared resource group. The review found four issues: a publicly readable storage container, unrestricted inbound access, no managed identity and a region mismatch. The most critical finding was the public container, where deployment notes could be read by anyone with the file's URL. The app should not be promoted until these findings are addressed.

## THE PRIORITY CALL

**Close the public container immediately**. Its data is on the public internet and can be read now by anyone who finds the URL, with no account or sign-in.

## CONTEXT AND SCOPE

 A new service deployed by an intern on a late Friday into a lab resource group. This review was carried out before promoting it to production. 
- **Environment:** the live, multi-user Mad Hat Labs Azure training tenant
- **Access level:** Reader
- **In scope:** the Function App func-intern-notify and its storage account

## METHOD

There was no written standard or checklist for this review. Instead, I compared the new deployment against an existing healthy production service in the shared resource group, using that service's configuration as the baseline.

The comparison covered four review areas:

1. Deployment region
2. Managed identity
3. Storage account containers
4. Inbound access restrictions

**Limitation:** with no written standard, the review relied on the production baseline being correctly configured.
## Findings

### F1: The Where (Deployment Region)

The region of the newly deployed function was in AustraliaEast whereas rest of storage of the entire lab tenant was in CentralUS.

![fig.1](/evidence/w4_1_location.png)
<p align="center"><em>Fig. 1: func-intern-notify region (Australia East)</em></p>

![fig.2](/evidence/w4_2_mainLocation.png)
<p align="center"><em>Fig. 2: Region of existing lab resources (Central US)</em></p>

This would not only make the newly deployed service slow since data has to travel thousand of miles to talk with storage. It also adds cost due to unnecessary data egress. Azure doesn't charge to put data in but it will incur charge to move data from a region to another region.
Because the Function and the rest of Storage in Mad Hat Labs are in different regions, moving data between them triggers those egress billing meters.

**Recommendation**: Redeploy *func-intern-notify* and associated resource group to CentralUs.

### F2: The Who (How the App Authenticates)
The application had no managed identity attached, which means it authenticates to storage with a stored credential.

![fig. 3](/evidence/w4_3_no_userAssignedId.png)
<p align="center"><em>Fig. 3: No user-assigned managed identity</em></p>

![fig. 4](/evidence/w4_4_no_systemAssignedId.png)
<p align="center"><em>Fig. 4: System-assigned managed identity not enabled</em></p>

On the other hand, opening the identity blade of the healthy service in production resource group, I observed a user assigned managed identity.

![fig. 5](/evidence/w4_5_baselineID.png)
<p align="center"><em>Fig. 5: Production baseline with a user-assigned managed identity</em></p>

A stored secret is a less secure way to authenticate than a managed identity. With a managed identity, Azure handles the credential, so there is no secret in the app's configuration to be stolen. If a stored credential is stolen, it can be used to access the storage account.

**Recommendation**: Create a managed identity for func-intern-notify. A user-assigned identity matches the production baseline. New services should avoid stored credentials unless they are strictly necessary.

### F3: The Leak (Publicly Readable Data)
Opening the intern's storage account for the service app, intern deployed, I found a container with anonymus access level **Blob**. It means this container can be accessed publicly. Other containers in that storage account had **private** anonymous access level.
Inside that public container, a blob file was found. Copying the URL found from the properties page of this file and opening the url in a browser, I was able to read notes specific to this deployment without signing in.. Anyone in the internet, with no account, no token and no sign-in can read the data. Under no circumstances, private data shouldn't be accessible publicly. This is a direct risk to the confidentiality of the stored data.

The other containers in the same storage account were Private.

![fig.6](/evidence/w4_6.png)
<p align="center"><em>Fig. 6: Container access levels in the storage account</em></p>

![fig.7](/evidence/w4_7.png)
<p align="center"><em>Fig. 7: Blob file in the public container</em></p>

![fig.8](/evidence/w4_8.png)
<p align="center"><em>Fig. 8: Blob URL on the properties page</em></p>

![fig.9](/evidence/w4_9.png)
<p align="center"><em>Fig. 9: Blob contents opened without authentication</em></p>

**Recommendation**: Close the public container immediately by setting its anonymous access level to Private. Every resource should be accessible only to those who need it and only with authentication.

### F4: The Door (Unrestricted Inbound Access)
In func-intern-notify, under **Settings > Networking**, inbound access was enabled with no access restrictions. The only entry was set to "Action: Allow" and "Source: Any", and the "Unmatched rule action" was set to Allow.

![fig.10](/evidence/w4_10.png)
<p align="center"><em>Fig. 10: func-intern-notify inbound access settings</em></p>

![fig.11](/evidence/w4_11.png)
<p align="center"><em>Fig. 11: func-intern-notify inbound access settings</em></p>

On the other hand, same location for the healthy production baseline had a deny rule and unmatched traffic was denied. This rule locks down the whole front door. 
This closes off inbound access to the service completely.

![fig.12](/evidence/w4_12.png)
<p align="center"><em>Fig. 12: Production baseline inbound access settings</em></p>

![fig.13](/evidence/w4_13.png)
<p align="center"><em>Fig. 13: Production baseline inbound access settings</em></p>

func-intern-notify runs scheduled jobs, so it never needs to answer an inbound request. Allowing traffic from any source exposes the app unnecessarily and increases its attack surface. Although no unauthorised activity was found in this review, there is no reason for this access to exist.

**Recommendation**:
Add a single deny rule to close inbound access, matching the production baseline. Adding one rule switches all unmatched traffic to an implicit deny.

## THE PRIORITY CALL

This review found 4 issues with the new service: inappropriate region, missing any managed identity, a public container and inbound access to function app.

| Priority | Finding | Why this priority | Fix |
|----------|---------|-------------------|-----|
| Very High | F3: Publicly readable storage container | Data is exposed now, with no authentication needed. Confirmed with a private-browser test. | Set the container's anonymous access level to Private. |
| High | F4: Unrestricted inbound access | The app accepts traffic from any source, although it never needs inbound requests. This increases the attack surface. | Add a single deny rule so that unmatched traffic is denied. |
| Medium | F2: No managed identity | The app most likely relies on a stored credential, which can be stolen. | Attach a user-assigned managed identity with a scoped role on the storage account, and remove the stored credential. |
| Low | F1: Region mismatch | Causes extra latency and cost, but no security exposure. | Redeploy into the platform's standard region, Central US. |

Close the public storage container immediately, by setting its access level to Private, before addressing the other findings.

## Recommendations

**Do not promote to production until:**
1. The public container is closed by setting its anonymous access level to Private. (F3)
2. Inbound access is closed with a single deny rule, so all unmatched traffic is denied. (F4)
3. A user-assigned managed identity is attached with a scoped role on the storage account, and the stored credential is removed. (F2)
4. The app is redeployed into the platform's standard region, Central US. (F1)

## Pre-deployment checklist

- [ ] No resource or storage container is publicly accessible without authentication.
- [ ] The deployment region has been checked against the platform standard for egress cost and latency.
- [ ] The app authenticates with a managed identity, not a stored credential.
- [ ] Inbound network access denies all non-essential traffic instead of being left at the default.

## What Surprised Me

I was surprised that the container's data could be read without any authentication at all. I was also surprised that adding a single inbound access restriction rule changes how all unmatched traffic is handled.

 ## Lessons learned

- The access and exposure of new resources must be set up carefully, and as early as possible, during building and deployment, in line with least privilege and zero trust. This is the shift-left approach to security.
- The deployment region of a resource matters, because of the cost and latency it can introduce.
- A managed identity removes the whole risk of a credential breach.