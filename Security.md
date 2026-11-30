# Security

The canonical policy is [SECURITY.md](https://github.com/Jihoo125/m3e-linux/blob/main/SECURITY.md) in the repository; this page mirrors it.

## Supported versions

| Version | Supported |
|---|---|
| 0.2.x (current: 0.2.1) | Yes |
| 0.2.0 and earlier (incl. 0.1.x) | No - upgrade to the latest release |

## Reporting a vulnerability

**Do not open a public GitHub issue for security vulnerabilities.**

Email **jihoo.lee@jihoo125.it.kr** with a description and impact, reproduction steps or PoC, the affected component and ISO version/SHA-256, and (for VM issues) the hypervisor/firmware/guest configuration. If GitHub's private vulnerability reporting is enabled on the repository, you can use that instead.

This is a small alpha project: response is best-effort, with acknowledgment as soon as possible and credit in the fix notes if you want it. Confirmed fixes land on `main`, ship in the next alpha tag, and are documented in the release checklist.

## Intentional behaviors (not vulnerabilities)

- The live session auto-logins as `materialized` / `materialized` - a public evaluation credential for isolated VM use only.
- The `matbrowser` wrapper relaxes the Firefox content sandbox in the live image for evaluation; don't use the live image as a daily browser.
- The ISO's GRUB is unsigned, so Secure Boot must be off; signed reproducible images are on the roadmap.

## Security-relevant design

- Only `matinstall-core` is privileged, polkit-gated (D-027); destructive disk operations need explicit opt-in, root and a real disk probe. Installer tests are dry-run only.
- No telemetry; crash/test artifacts stay local unless explicitly shared (D-028).
- Compositor, theme service and shell run per-user; theme artifacts are written atomically under `/run/user/$UID/materialized/`.

Related: [Roadmap and Status](Roadmap-and-Status) (signed-image and hardware-validation milestones), [Running the Live ISO](Running-the-Live-ISO) (VM isolation guidance).