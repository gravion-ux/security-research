# WP Migration Duplicator 1.6.2 — Vendor-Confirmed Findings (Incomplete Fix + Ungated Feedback Endpoint)

| Field | Detail |
| --- | --- |
| Product | WP Migration Duplicator (WordPress plugin by WebToffee) |
| Vendor | WebToffee |
| Affected versions | 1.6.2 (latest at time of testing) |
| Vulnerability | Incomplete fix of CVE-2026-120530; missing authorization on a feedback AJAX action (CWE-862) |
| Required privilege | Varies by finding; verified with lab test accounts |
| Severity | Medium (estimated) |
| Disclosed | 25 Nov 2026, privately to the vendor; vendor confirmed both findings |
| Tested | Local lab only; no production site touched |

## Summary

Two findings in WP Migration Duplicator 1.6.2 were verified in a local
lab and reported privately to WebToffee. The first is an incomplete fix
of CVE-2026-120530: the earlier patch closed the reported path but left
a sibling path reachable. The second is a feedback AJAX action that
runs without the authorization check its neighbouring actions perform.

WebToffee confirmed both findings on 25 Nov 2026, forwarded them to
their development team for fixes, and confirmed that verified,
addressed issues are acknowledged in the plugin changelog. This
write-up stays at concept level while the vendor's fix is in progress:
no payloads, no endpoint details beyond what the vendor has already
confirmed publicly to the reporter.

## Impact

An incomplete fix leaves the originally reported weakness class
reachable through a neighbouring path, so sites that updated for
CVE-2026-120530 could reasonably believe they were covered while one
route remained open. An ungated feedback action lets unauthenticated
requests trigger behaviour the plugin intends for its own settings
screens. Both findings were confirmed by the vendor against the
shipped 1.6.2 code.

## Reproduction

1. In a local lab with WP Migration Duplicator 1.6.2, exercise the
   sibling path left open by the CVE-2026-120530 patch with a lab test
   account and observe the protected behaviour still reachable.
2. Send a request to the feedback AJAX action without the credentials
   or nonce the neighbouring actions require, and observe the action
   executing anyway.

Both behaviours were reproduced in the lab before disclosure and
confirmed by the vendor's team from the report.

## Remediation

Close the sibling path with the same check the original CVE-2026-120530
fix applied, and add the standard capability and nonce verification to
the feedback action so every state-changing action in the plugin is
gated the same way.

## Notes

- Reported privately to WebToffee; the vendor confirmed both findings
  on 25 Nov 2026 and forwarded them to their development team.
- WebToffee has no bug bounty programme; verified, addressed issues
  are acknowledged in the plugin changelog, and the credit name
  Priyanshu Kumar Thakur was confirmed with the vendor.
- This summary will be updated with the fixed version once the vendor
  ships it and the fix is re-tested in the lab.
