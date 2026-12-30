# IT Helpdesk Triage Pilot

Private Artscape IT support assistant built around the Artscape IT Helpdesk Operating Policy.

## Supported topics
- Password reset guidance
- MFA lockout escalation
- Corporate VPN troubleshooting
- Incident priority and response SLA guidance
- Approved software and Shadow IT rules

## Limitations
The assistant does not access live accounts, reset passwords, restore MFA, create tickets, or track ticket status. It provides policy-based guidance and escalation information only.

## Repository structure
```text
IT-Helpdesk-Triage-Pilot/
├── .codex-plugin/
│   └── plugin.json
├── plugin.json
├── skills/
│   └── it-helpdesk/
│       ├── SKILL.md
│       └── references/
│           └── IT_Helpdesk_Policy.md
└── README.md
```

## Policy source
Company-specific instructions are grounded in `skills/it-helpdesk/references/IT_Helpdesk_Policy.md`.

## Version
Source files correspond to the private plugin release version 0.1.4.
