# Artscape Technologies - IT Helpdesk Operating Policy

## Section 1: Password & MFA Resets

Employees must use the self-service portal (`https://sso.artscape.internal/reset`). If locked out of MFA, contact IT Security via phone verification. Never share passwords or OTP codes in chat or email.

## Section 2: Corporate VPN Troubleshooting

1. Confirm home internet connectivity is active.
2. Restart the GlobalProtect VPN client and select the nearest regional gateway.
3. Clear stale DNS cache (`ipconfig /flushdns` on Windows).
4. If Error `VPN-403` appears, your certificate has expired-log a P2 ticket.

## Section 3: Incident SLA Tiers

- **P1 (Critical - 15 min response):** Company-wide outage, SSO down, or suspected security breach.
- **P2 (High - 4 hr response):** Individual VPN lockout, laptop boot failure, or blocked work.
- **P3 (Standard - 24 hr response):** Software license requests, monitor accessories, or minor bugs.

## Section 4: Approved Software & Escalation

Only software in the Company App Catalog is permitted. Shadow IT tools are prohibited. Escalate unresolved issues to `itsupport@artscape.internal`.
