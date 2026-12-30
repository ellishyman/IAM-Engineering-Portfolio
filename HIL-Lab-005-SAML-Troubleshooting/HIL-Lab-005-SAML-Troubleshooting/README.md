# Lab 005 — SAML SSO Troubleshooting & Incident Recovery

**Environment:** Hyman Identity Labs — personal Microsoft Entra ID tenant  
**Application:** HIL – SAML Test Application (Microsoft SAML Toolkit)  
**Protocol:** SAML 2.0, service provider (SP)-initiated federation  
**Incident:** INC-005 | **Date:** December 29–30, 2026 (local time)  
**Status:** Resolved; application access and successful sign-in log verified

## Objective

Simulate a controlled enterprise application outage, reproduce an SSO failure, identify its root cause through Entra sign-in logs, restore the configuration, and validate recovery.

This lab builds on [Lab 004 — SAML SSO Implementation](../HIL-Lab-004-SAML-SSO).

## Incident summary

An authorized test user (Ashley Brooks) could access the SAML Toolkit before the change. A deliberate modification to the registered Reply URL (Assertion Consumer Service, or ACS, endpoint) caused Microsoft Entra ID to reject the application's SAML authentication request with error **AADSTS50011**. The original Reply URL was restored, and both application access and an Entra success event were observed afterward.

## Investigation and remediation

1. Opened the enterprise application. A preliminary test using the administrator account reached a Toolkit processing-error page; its underlying cause was not established. It was treated separately from the simulated incident.
2. Established a functional baseline using the assigned test user, Ashley Brooks. Recorded the original Basic SAML Configuration before editing.
3. Introduced a controlled mismatch by appending `-lab-invalid` to the existing Reply URL in Entra. The original Identifier and Sign-on URL were not changed.
4. Reproduced the failure from the original service provider sign-on URL using Ashley. Microsoft displayed AADSTS50011, explicitly reporting a Reply URL mismatch.
5. Located the failed interactive sign-in under the enterprise application's Sign-in events. Confirmed error code 50011 and matched the original browser error's request ID and correlation ID against the event details (private identifiers redacted from public evidence).
6. Removed the test suffix and restored the exact original Reply URL. Saved the corrected configuration.
7. Retested access as Ashley using My Apps. The enterprise application was available and the SAML Toolkit displayed an authenticated session.
8. Reviewed the subsequent Entra success event, then captured the event list showing the baseline, failure, and recovery.

## Root cause analysis

The service provider's AuthnRequest specified the original ACS URL. Entra's configured Reply URL had been deliberately altered, so it did not match the URL in the request.

```text
Service provider (SAML Toolkit)
    | AuthnRequest with original ACS URL
    v
Identity provider (Microsoft Entra ID)
    | Compare request ACS with registered Reply URL
    |
    +-- Mismatch: AADSTS50011; authentication flow stops
    |
    +-- Match: federation can proceed (subject to other checks)
```

The mismatch was rejected by the identity provider in this test, not by the service provider. The browser error and matching Entra log event distinguish this from an application assignment failure or an unrelated service provider processing error.

For clarity, the endpoint identifiers are omitted below:

| Setting | Baseline / restored | Deliberately broken |
|---|---|---|
| Reply URL | `https://samltoolkit.azurewebsites.net/SAML/Consume/[REDACTED]` | Same URL with `-lab-invalid` appended |
| Entity ID | Unchanged | Unchanged |
| Sign-on URL | Unchanged | Unchanged |

## Incident timeline and validation

Times shown in the Entra event list are local to the lab.

| Event | Local date and time | Observed outcome |
|---|---|---|
| Baseline | Dec 29, 11:56:04 PM | Success, code 0 |
| Controlled failure | Dec 30, 12:06:53 AM | Failure, code 50011 |
| Configuration restored | Dec 30, before recovery test | Original ACS value visible in configuration |
| Recovery | Dec 30, 12:18:06 AM | Success, code 0; authenticated Toolkit session observed |

The failure and recovery sign-in events were approximately 11 minutes and 13 seconds apart. This is the interval between two recorded events, not a measurement of a production outage or a formal SLA.

![Final event timeline showing recovery, failure, and working baseline](screenshots/11-final-sign-in-timeline.png)

**Validation result:** Passed. The configured Reply URL was restored, the assigned user reached the application again, and Entra recorded a subsequent successful sign-in. The success event lists single-factor authentication; this lab does not claim a new MFA challenge was verified.

## Preventive measures

- Capture working settings and a rollback plan prior to federation changes.
- Verify the registered ACS against the service provider's trusted metadata or configuration before saving.
- Test with an assigned non-administrator identity in an independent session.
- Correlate browser error details with sign-in events before selecting a remediation.
- Document both configuration restoration and end-to-end functional recovery.

## Skills demonstrated

Microsoft Entra ID · SAML 2.0 federation · Enterprise applications · ACS/Reply URL troubleshooting · Sign-in log investigation · Request and correlation ID analysis · Change rollback · Incident remediation and validation

## Screenshot evidence

| Evidence | Description |
|---|---|
| [00](screenshots/00-application-overview.png) | Target enterprise application overview |
| [00a](screenshots/00a-admin-pretest-processing-error.png) | Separate preliminary administrator-account Toolkit error |
| [01](screenshots/01-baseline-sso-success.png) | Working authenticated Toolkit session before change |
| [02](screenshots/02-original-saml-configuration.png) | Original settings; frame extracted from the user's recording (lower resolution) |
| [03](screenshots/03-intentional-reply-url-mismatch.png) | Controlled invalid Reply URL suffix |
| [04](screenshots/04-browser-aadsts50011.png) | Browser error AADSTS50011 |
| [05](screenshots/05-failed-sign-in-details.png) | Failed interactive sign-in and failure reason |
| [06](screenshots/06-sign-in-events-before-remediation.png) | Failure and preceding successful baseline |
| [07](screenshots/07-reply-url-restored.png) | Original Reply URL restored |
| [08](screenshots/08-myapps-application-available.png) | Test user's My Apps application tile |
| [09](screenshots/09-successful-sso-retest.png) | Authenticated Toolkit session after remediation |
| [10](screenshots/10-successful-sign-in-details.png) | Successful Entra sign-in detail |
| [11](screenshots/11-final-sign-in-timeline.png) | Final baseline/failure/recovery event sequence |

## Privacy and scope

This is a simulated incident in a personal lab, not a production or employer incident. Evidence consists of authentic user-provided photos and one video frame. Images are cropped and irreversibly masked for public sharing; the original encoded SAML response is excluded. Fictional test-user display names and the public application hostname remain where useful. Original IDs were inspected privately for correlation; the redacted public screenshots do not independently expose those values.

