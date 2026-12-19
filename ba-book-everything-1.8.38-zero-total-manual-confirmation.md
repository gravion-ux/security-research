# BA Book Everything 1.8.38 — Zero-Total Orders Skip Manual Confirmation

| Field | Detail |
| --- | --- |
| Product | BA Book Everything (WordPress plugin, Booking Algorithms) |
| Vendor | Booking Algorithms |
| Affected versions | 1.8.38 (manual availability confirmation configured) |
| Vulnerability | Business logic — zero-total orders skip manual confirmation |
| Required privilege | Customer placing a zero-total booking |
| Severity | Medium (estimated) |
| Disclosed | 5 Dec 2026, privately to the vendor; fixed in 1.8.39 |
| Tested | Local lab only; no third-party site was tested |

**Researcher:** Priyanshu Kumar Thakur · [github.com/gravion-ux](https://github.com/gravion-ux) · [Portfolio](https://gravion-ux.github.io/portfolio/)
**Product:** BA Book Everything (WordPress plugin, Booking Algorithms)
**Affected:** 1.8.38 (manual availability confirmation configured)
**Fixed:** 1.8.39 — vendor-confirmed, changelog credit
**Credit:** "Reported by Priyanshu Kumar Thakur, https://github.com/gravion-ux" — [WordPress.org changelog](https://wordpress.org/plugins/ba-book-everything/#developers)

## Summary

When a booking was configured for manual availability confirmation, a
zero-total order could still be completed immediately as `payment_received`
instead of going to the administrator for confirmation. A non-zero manual
order correctly went to `av_confirmation`, so the manual gate was skipped
only on the zero-total path.

## Impact

A site owner who chose manual confirmation could have scarce slots, rentals
or appointments confirmed without the review they configured.

## Verification and disclosure

Verified in a local WordPress lab only; no third-party site was tested.
Reported privately to the vendor on 5 Dec 2026. The vendor confirmed the fix
in BA Book Everything 1.8.39 on 11 Dec 2026 and published the changelog
credit above on WordPress.org (confirmed 14 Dec 2026). No bug bounty program
is operated by the vendor.

## Remediation

Route manual zero-total drafts to `av_confirmation` as well, and only
complete zero-total orders automatically when confirmation mode is automatic
or payment is already expected. This is the direction the vendor's 1.8.39
security update implements: manual order confirmation can no longer be
skipped for orders with zero amount.

## Reproduction

In a local WordPress lab with BA Book Everything 1.8.38 and manual
availability confirmation configured, a zero-total booking completed
immediately as `payment_received` instead of moving to `av_confirmation`
for administrator review. A non-zero manual order correctly went to
`av_confirmation`, confirming the manual gate was skipped only on the
zero-total path.

## Notes

Vendor-confirmed and fixed in 1.8.39, with changelog credit to
Priyanshu Kumar Thakur on WordPress.org. No bug bounty program is
operated by the vendor.
