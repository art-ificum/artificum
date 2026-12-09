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

## What the app does with your data

- Documents are processed locally. Files are read from the folder you select and written to
  the output folder you select.
- Text that is sent to a model provider is sent from your machine using your own API key.
  Nothing is routed through our servers. The provider's terms apply to that traffic.
- We store the email address and order reference needed to deliver a licence and to process
  refunds. We do not sell or share it.

## Verifying a build

Release archives are published with a SHA-256 checksum in `SHA256SUMS.txt`, in the release
note, and at <https://artificumhub.com/api/release/latest>. Builds are not yet code-signed;
the publisher name prompt in Windows SmartScreen is expected until a certificate is
installed. Always check the hash before running a build you downloaded.