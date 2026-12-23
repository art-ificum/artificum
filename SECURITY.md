# Security policy

## Reporting a vulnerability

Email <hello@artificumhub.com> with "SECURITY" in the subject. Please include the version
(`Help → About`), the steps to reproduce, and the impact you believe it has. Do not open a
public issue for a security report.

We aim to acknowledge within two business days and to ship a fix or a mitigation within
30 days for issues that affect licence handling, update delivery or local file handling.

## Scope

In scope: the desktop application, the update channel (`/api/release/*`), the licence and
delivery endpoints, and <https://artificumhub.com>.

## Data handling

Local invoice checks and Excel export process the files on your Windows PC. Email sign-in and licence management use Artificum's account services. Optional online AI tasks send relevant inputs to the selected provider; an authorized official session or configured screening credentials may enable prompt screening. The [privacy policy](https://artificumhub.com/privacy) describes the data flows.

## Verifying a build

Verify the direct-download Windows installer against the [official Setup manifest](https://artificumhub.com/api/release/setup) using the [verification guide](docs/verify.md). The standalone installer is unsigned; a matching checksum does not authenticate the publisher. If Windows blocks the installer, leave security protections on. The [Microsoft Store](https://apps.microsoft.com/detail/9PJTRQMDMP9P) is a separate signed distribution channel.
