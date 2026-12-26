# Website Security Audit: OWASP Top 10 Case Study

A security audit and hardening of a live small-business website that I own and operate.

- **Scope:** PHP 8.x and static HTML on shared hosting. No database, no user login.
- **Method:** Configuration and code review against the OWASP Top 10, followed by fixes and re-testing.
- **Authorization:** I own the site. Sensitive details are left out on purpose.

## Findings and fixes

| Finding | OWASP 2021 category | Fix |
|---|---|---|
| Public duplicate copy of the site, including a second copy of a mail credential | A05 Security Misconfiguration | Removed the copy and confirmed it returns 404 |
| Mail credential hardcoded in a script inside the web root | A05 Security Misconfiguration | Moved it outside the web root and rotated the password |
| Debug option on the contact form leaked internal information | A05 Security Misconfiguration | Removed the option |
| PHP version close to end of security support | A06 Vulnerable and Outdated Components | Upgraded PHP 8.2 to 8.3 |
| Missing browser security headers | A05 Security Misconfiguration | Added five headers and verified them live |
| No rate limit on the contact form | A04 Insecure Design | Added per-IP throttling |

## Verification

- HTTPS active, with HTTP redirecting to HTTPS
- Host malware scan came back clean
- File permissions set to 755 (folders) and 644 (files)
- `.git` and `.env` requests return 403
- Contact form script re-checked for errors after every change

## Lessons learned

1. **Old copies are attack surface.** A forgotten backup folder can undo every fix on the main site.
2. **Moving a secret is not enough.** Once exposed, it has to be rotated.
3. **Re-test after every change.** Small steps make a break easy to trace.

## Limitations

This was a review of my own site, not an independent penetration test. AI tools assisted with the review and fixes.

## Skills used

OWASP Top 10, PHP hardening, secrets management, HTTP security headers, rate limiting, remediation testing, technical reporting
