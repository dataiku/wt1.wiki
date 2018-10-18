This document describes how WT1 uses cookies on websites.

WT1 uses first-party cookies to:
* Distinguish unique visitors
* Distinguish sessions
* Store visitor parameters
* Store session parameters

First-party cookies mean that the cookies are associated to the tracked domain, not to the tracker domain. This does not allow cross-domain tracking. First-party cookies are generally accepted by all browsers.

WT1 sets the following cookies.

| Cookie name   | Expiration time | Description                                                                     |
|---------------|-----------------|---------------------------------------------------------------------------------|
| `__wt1vic`    | 2 years         | Stores the unique identifier for a visitor. Used to distinguish unique visitors |
| `__wt1sic`    | 30 minutes      | Stores a session identifier. Used to distinguish sessions                       |
| `__wt1vpc`    | 2 years         | Stores the visitor-level custom variables                                       |
| `__wt1vsc`    | 30 minutes      | Stores the session-level custom variables                                       |

By default, the cookies are set on the domain specified by `document.location.host` (ie, the "current website") on the `/` path.

### Optional third-party cookies system

In addition to the first-party cookies system, WT1 can also position a single third-party cookie.

Third-party cookies are associated to the tracker domain and can be used for cross-site tracking, to uniquely identify a single visitor across many websites using the same WT1 instance. 

**Many browsers now defaults to blocking third-party cookies because they can be used for invasive tracking. It is to be expected that more and more browsers will do the same**

Third-party cookie tracking is enabled by adding a thirdPartyCookies=true parameter in the configuration file.

Third-party tracking enables the following two additional cookies:

| Cookie name    | Expiration time | Description                                                                               |
|----------------|-----------------|-------------------------------------------------------------------------------------------|
| `__wt1tpvic`   | 2 years         | Stores a unique cross-site identifier for a visitor. Used to distinguish unique visitors. |
|  `__wt1optout` | 5 years         | Stores value "1" when the user has opted out third party cookie tracking.                 |

### Third-party cookie tracking opt-out system

When third-party cookie tracking is enabled, the following HTTP entry points can be used to implement an IAB-compliant opt-out system:

| URL (from the webapp's root)   | Usage                                               | Notes                                                    |                                           |
|--------------------------------|-----------------------------------------------------|----------------------------------------------------------|-------------------------------------------|
| `/public/cookie/status`        | Queries the opt-out status for this user            | "Returns one of cookie                                   | nocookie or optedout as described below." |
| `/public/cookie/optout`        | Lets this user opt out third-party cookie tracking. | Redirects to the opt-out status page above upon success. |                                           |
| `/public/cookie/optin`         | Lets this user opt in third-party cookie tracking.  | Redirects to the opt-out status page above upon success. |                                           |