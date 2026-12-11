# Security policy

Report suspected vulnerabilities privately through a verified owner contact channel.
Never post credentials, private customer information, or unpatched exploit details in public issues.

## Workflow safeguards

Repository workflows use reviewed action releases pinned to full commit SHAs,
read-only repository permissions for checks, and explicit job timeouts. Checkout
does not persist credentials. Dependabot proposes weekly action updates; review
them before merging. Deployment permissions are granted only where needed. CodeQL security analysis
has a separate job with permission to upload security results; it scans Actions,
JavaScript, and Python where present on pull requests, main, and a weekly schedule.

The Static site and input safety job runs the existing repository checks on pull requests and pushes to main.

GitHub-hosted workflow logs remain subject to retention and deletion permissions.
These workflow safeguards do not create an immutable external log archive or an
automatic anomaly-based token revocation service. Keep credentials narrowly scoped
and revoke exposed credentials promptly. VS Code extension enforcement belongs in
application or managed-device policy, not repository extension recommendations.
