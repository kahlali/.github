# Security Policy

[繁體中文](SECURITY.zh-TW.md)

This policy applies to every repository in the [kahlali](https://github.com/kahlali) organisation that does not have a `SECURITY.md` of its own. For the container image (known limitations, release signing key, SBOM), see the [kahlali-container security policy](https://github.com/kahlali/kahlali-container/blob/main/SECURITY.md).

## Reporting a vulnerability

Please **do not** open a public issue. Report it privately:

- **Preferred:** GitHub private vulnerability reporting ("Report a vulnerability" on the Security tab of the affected repository).
- **If you do not use GitHub:** email **security@kahlali.org**. We do not publish a PGP key yet; if you need encrypted mail, say so in a first message without details and we will arrange it.

Include the repository, the version you used (release tag, or commit), how you built or ran it, steps to reproduce, and the impact you see. **Do not include passwords, private keys or tokens.**

What to expect:
- We read every report. Kahlali is maintained by one person, so there is **no guaranteed time** for a reply, an assessment or a fix.
- We will tell you whether we consider it in scope, and what we plan to do about it.
- Coordinated disclosure: we ask for up to **90 days** before public disclosure, shorter if a fix ships sooner or the issue is actively exploited. Reporters are credited unless they prefer not to be.

## How we handle a report

| Step | What happens |
|---|---|
| 1. Acknowledge | We tell you that we have read the report. |
| 2. Triage | We reproduce it, decide scope and severity (CVSS v4.0), and tell you the result. |
| 3. Fix | If we fix it, the fix goes into a later preview release. There is no fixed release schedule. |
| 4. Publish | a GitHub Security Advisory on the affected repository and a line in the release notes, with a CVE where one applies; reporters credited unless they decline |

None of these steps has a guaranteed time. If a vulnerability is being **actively exploited**, tell us so in the first message: we look at it first, and may publish a mitigation before a fix is ready.

Issues in upstream components (AOSP, Mesa, the host kernel …) are reported upstream by us when they affect the image. When a release includes an upstream fix, the release notes say so.

## Supported versions

- Fixes, if any, go only into the **latest release** of each repository (or its `main` branch where there are no releases yet), on a best-effort basis. There is **no committed support period** and no fixed update schedule for the preview.
- Support periods and response times for deployed products are part of a commercial agreement, not of these repositories.

## Scope

In scope: code in the Kahlali repositories (SDK, sample app, porting kit, host tools) and the container image we build.

**Out of scope** — please report these to their maintainers:
- upstream projects we have not changed (for example AOSP, Gradle, Python packages); tell us too if they affect a Kahlali release;
- the host operating system and container runtime you run Kahlali on;
- your own apps, and builds you modified yourself.

The software in these repositories comes without warranty, as stated in each repository's license; this policy describes how we handle reports, not a support commitment.
