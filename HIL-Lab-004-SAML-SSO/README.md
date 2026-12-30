# Lab 004 — SAML 2.0 Single Sign-On Implementation

**Environment:** Hyman Identity Labs (personal Microsoft Entra ID practice tenant)  
**Identity provider (IdP):** Microsoft Entra ID  
**Service provider (SP):** Microsoft Entra SAML Toolkit  
**Date:** December 24, 2026 (local time)  
**Status:** Implementation and both functional access tests passed. Log review completed; exact denial-event correlation remains unverified.

## Objective

Integrate a SAML 2.0 enterprise application with Microsoft Entra ID, require explicit user assignment, and validate federated authentication and access enforcement.

## Implementation

1. Created the HIL - SAML Test Application from the enterprise application gallery.
2. Configured SAML single sign-on and downloaded the public SAML signing certificate in raw format.
3. Registered a matching test identity on the toolkit and configured the service provider with the Entra login URL, issuer identifier, logout URL, and certificate.
4. Updated Entra's Entity ID, Reply URL (ACS), and Sign-on URL to match the generated service provider endpoints.
5. Verified that NameID uses the Email address format and the `user.userprincipalname` attribute.
6. Enabled required assignment and assigned Ashley Brooks directly; James Carter remained unassigned.
7. Used separate private-browser sessions for positive and negative SP-initiated sign-in tests.

## Validation

| Test | Expected | Actual | Result |
|---|---|---|---|
| Ashley Brooks (assigned) | Federated sign-in allowed | Returned to authenticated toolkit session after Entra sign-in and MFA | Pass |
| James Carter (unassigned) | Application access denied | Microsoft displayed AADSTS50105, explicitly citing lack of assignment | Pass |
| Review sign-in activity | Locate sign-in evidence | Ashley's successful application sign-in and James's interrupted event visible | Pass (log review) |

James's selected interrupted sign-in detail appears to describe password expiration/reset, not the assignment-denial event. The later AADSTS50105 browser error independently establishes denial due to lack of assignment. The exact corresponding denial event was not verified in Entra logs; further correlation would be a useful follow-up. The video frame is low-resolution.

## What this demonstrates

- Enterprise application integration and SAML trust configuration
- Service-provider-initiated federation, NameID mapping and certificate-based assertion verification
- MFA during sign-in
- Application-level least privilege through explicit user assignment
- Positive and negative access testing
- Evidence-based identity troubleshooting using application errors and sign-in logs

## Screenshot evidence

All image files are in the [screenshots](screenshots/) directory.

| Screenshot | What it shows |
|---|---|
| 01 | Selecting the SAML Toolkit from the application gallery |
| 02 | Initial SAML settings and attribute/claim mappings |
| 03 | Certificate download options and identity provider configuration |
| 04 | Test user profile |
| 05 | Direct enterprise application assignment |
| 06 | Enterprise application properties |
| 06b | Assignment required and visibility settings (video frame) |
| 07 | Initial Microsoft sign-in prompt during troubleshooting |
| 08 | SAML Toolkit landing page |
| 09 | Registered toolkit test account |
| 10 | Service provider federation configuration |
| 11 | Generated service provider sign-in and ACS endpoints |
| 12 | Updated Entra SAML endpoints |
| 13 | Verified NameID format and source attribute |
| 14 | Successful federated session for assigned user |
| 15 | Unassigned user denied: AADSTS50105 |
| 16 | Sign-in log results: success and interrupted |
| 17 | Interrupted sign-in details (cropped video frame; low resolution) |

## Privacy

These are authentic lab screenshots cropped and permanently redacted to protect tenant-specific identifiers, account domains, IDs, private configuration endpoints and other identifying information. Fictional lab names and public application endpoints are retained for context. No passwords, certificate files, tokens, raw videos, or original unredacted screenshots are included.

This is a personal lab, not a production deployment or employer environment.
