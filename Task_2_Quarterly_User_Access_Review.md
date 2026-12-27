# Task 2: Quarterly User Access Review

**Company:** Ghatpath Coach Lines Pvt Ltd (fictional)  
**Review date:** 30 November 2026  
**Scope:** Certificate-level review using `START-HERE.md` and the access policy.

## Review method

- Used 30 November 2026 as the review date.
- Treated an employee as a leaver when the current HR record had `status = Left` and an exit date on or before the review date.
- Treated a contractor as expired when `access_end` was before 30 November 2026. The end date itself is the last permitted day.
- Checked directory accounts using `employee_id`; checked VPN accounts by matching their username to the directory username; checked contractor email accounts in the Booking Console against the contractor work email.
- Applied the policy's enabled values: directory `TRUE`, VPN `yes`, and Booking Console `Active` or `Locked`.

## Findings

| Person | System | Problem | What to do |
|---|---|---|---|
| Aarti Deshpande (GCL-0181) | Directory | Account `aarti.deshpande` is enabled (`TRUE`) although the employee's exit date was 14 November 2026. | Disable the directory account within 1 working day. |
| Aarti Deshpande (GCL-0181) | VPN | VPN account `aarti.deshpande` is enabled (`yes`) after the employee's exit date of 14 November 2026. | Disable the VPN account within 1 working day. |
| Harshad Shaikh (GCL-0182) | Directory | Account `harshad.shaikh` is enabled (`TRUE`) although the employee's exit date was 16 October 2026. | Disable the directory account within 1 working day. |
| Harshad Shaikh (GCL-0182) | VPN | VPN account `harshad.shaikh` is enabled (`yes`) after the employee's exit date of 16 October 2026. | Disable the VPN account within 1 working day. |
| Madhuri Gavade (GCL-0037) | VPN | VPN account `madhuri.gavade` is enabled (`yes`) although the employee's exit date was 30 September 2026. The directory account is disabled, but the separate VPN account remains enabled. | Disable the VPN account within 1 working day. |
| Seema Pujari (CTR-04) | Booking Console | Contractor access ended on 31 October 2026, but `ext.seema.pujari@ghatpath.example` is still `Active`. | Disable the Booking Console account within 1 working day and notify the sponsor. |
| Kailas Sawant (CTR-12) | VPN | Contractor access ended on 15 November 2026, but VPN account `ext.kailas.sawant` is enabled (`yes`). | Disable the VPN account within 1 working day and notify the sponsor. |

## Accounts checked with no active-access finding

- **Expired contractor Anita Kamat (CTR-09):** directory account `ext.anita.kamat` is `FALSE` and Booking Console account `ext.anita.kamat@ghatpath.example` is `Disabled`.
- **Expired contractor Seema Pujari (CTR-04):** no enabled directory or VPN account was identified; the active Booking Console account is listed above.
- **Expired contractor Kailas Sawant (CTR-12):** directory account `ext.kailas.sawant` is `FALSE`; the enabled VPN account is listed above.

## Message to the IT team

Hi IT Team,

During the quarterly access review dated 30 November 2026, I identified seven active accounts that still belong to former employees or contractors whose access periods have ended.

The most urgent issue is the five enabled accounts belonging to former employees: Aarti Deshpande has an enabled directory and VPN account, Harshad Shaikh also has both enabled, and Madhuri Gavade still has an enabled VPN account even though her directory account is disabled. These accounts should be disabled within one working day under the access policy because former employees must no longer be able to access company systems.

There are also two contractor accounts that need attention: Seema Pujari's Booking Console account is still Active, and Kailas Sawant's VPN account is still enabled. Please disable both within one working day and notify their sponsors.

Thank you for helping close these access gaps.

## Scope note

This is the certificate-level review described in `START-HERE.md`. It checks former employees in the directory and VPN exports, and checks expired contractors against the available account exports. It does not assess post-exit login/session activity or the optional full-project rules.
