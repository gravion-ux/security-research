# Booking Activities ≤ 1.19.8 — Unauthenticated Account Creation via Deactivated Booking Form

| Field | Detail |
| --- | --- |
| Product | Booking Activities (WordPress plugin, slug `booking-activities`) |
| Vendor | Booking Activities |
| Affected versions | ≤ 1.19.8 (verified on 1.19.7 and 1.19.8) |
| Vulnerability | Broken Access Control — registration allowed through a deactivated form (CWE-862) |
| Required privilege | None (unauthenticated) |
| Severity | Medium — CVSS 3.1 ≈ 5.3 (estimated) |
| Disclosed | 27 Nov 2026, privately to the vendor; fixed in 1.19.9 |
| Tested | Local lab only (WordPress 7.1.5 + Booking Activities 1.19.8); no production site touched |

## Summary

Booking Activities blocked deactivated or trashed booking forms from being
displayed and from accepting booking submissions, but the login and
registration AJAX controller was missed. The controller checked only that
the form had fields; it never checked that the form was active or
published. An unauthenticated visitor who knew the ID of a deactivated
form whose login field offered the new-account option could register a
new Subscriber account and be logged in immediately, even though the site
owner had disabled that form.

The finding was verified in a local lab on both 1.19.7 and 1.19.8, then
disclosed privately to the vendor. Version 1.19.9 fixed the issue, and
the vendor credited Priyanshu Kumar Thakur by name in the 1.19.9
changelog.

## Impact

Account creation through a form the owner deliberately switched off:
unwanted Subscriber accounts on sites that rely on closed or seasonal
booking forms, with immediate authenticated access to whatever a
Subscriber can reach on that install. The privilege gained is low, but
the control the owner exercised — deactivating the form — was silently
not honoured on the registration path.

## Reproduction

1. In a local lab, create a booking form with the login field's
   new-account option enabled, then deactivate the form.
2. As an unauthenticated visitor, submit a registration through the
   form's login/registration endpoint using the deactivated form's ID.
3. Observe that a new Subscriber account is created and the session is
   logged in, despite the form being inactive.

Verified in the lab on 1.19.7 and 1.19.8; re-tested after the vendor's
1.19.9 release, where the inactive-form registration is refused.

## Remediation

Check form status in the login/registration controller, not only in the
display and booking paths: refuse registration for forms that are not
active and published, exactly as booking submissions already were.

## Notes

- Disclosed privately to the vendor on 27 Nov 2026 after lab
  verification and a dedupe check against public records.
- Fixed by the vendor in version 1.19.9; the fix was re-tested in the
  lab and the inactive-form path no longer registers accounts.
- The 1.19.9 changelog credits Priyanshu Kumar Thakur for the report.
