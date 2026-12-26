# Security policy

Megan Labs is experimental research software, not a production or safety-critical system. No long-term support or guaranteed remediation timeline is promised.

## Reporting a vulnerability

If a repository offers GitHub's private vulnerability reporting, use **Security → Report a vulnerability**. Otherwise, ask its maintainer for a private reporting channel in a brief issue without vulnerability details. Do not publicly post exploit details, authentication information, personal data, or secrets.

Include the affected repository and commit, a clear description, steps needed to reproduce safely, the impact and possible mitigation. Avoid accessing other people's data or systems without authorization.

## Development safeguards

- Keep access to private research repositories limited to authorized contributors.
- Use 2FA and never share credentials.
- Never commit API keys, passwords, tokens, private datasets or credentials; use an authorized secret store.
- If a secret leaks, revoke and rotate it promptly. Removing it from the latest commit does not remove it from history.
- Review dependency updates, CI logs and security alerts; do not automatically merge unreviewed changes.
- Report issues responsibly; research code may have incomplete features or known limitations.
