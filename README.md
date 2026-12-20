<p align="center"><img src="assets/icon-256.png" width="112" height="112" alt="Artificum icon"></p>

# Artificum — Windows desktop AI workforce

Artificum is a Windows desktop app that turns a folder of invoices into a reconciled Excel ledger, a meeting recording into minutes plus an action list, and a prompt into DOCX, XLSX, PDF or CSV files. Files are processed locally and written to the folder you choose.

- Website: <https://artificumhub.com>
- Free download: <https://artificumhub.com/download/>
- Documentation: <https://artificumhub.com/docs/install/>
- Latest version: **v1.0.35**
- Release manifest: <https://artificumhub.com/api/release/latest>
- Support: <hello@artificumhub.com>

This repository is the **public release and verification channel** for a commercial, closed-source application. It contains release notes, checksums, verification instructions and issue tracking. Application source code is not published here.

## Current release

**v1.0.35** is the current Windows build. The core app is free to download and use. Pro is an optional one-time upgrade purchased inside the app; there is no subscription and no automatic renewal. The Microsoft Store build is submitted separately and may appear later than the direct download.

SHA-256: af960fbf1c841503695b16028ddac543b2c055f6ea4dfb025a483f3345d7d79c
Size: 347,387,374 bytes
Release notes: <https://github.com/art-ificum/artificum/releases>

## What the app does

| Job | Input | Output |
| --- | --- | --- |
| Invoice ledger | a folder of invoices or receipts (images or PDF) | invoice-ledger.xlsx plus a review sheet for anything it could not read |
| Meeting minutes | an audio or video recording | meeting-minutes.docx plus actions.csv |
| Documents | a prompt in the composer | DOCX, XLSX, PDF or CSV written to your output folder |

22 roles ship in the box (owner, trade SOHO, accountant, and 19 more), plus a workflow canvas for chaining steps. There is no cloud account and no subscription.

## System requirements

- Windows 10 or 11, 64-bit
- About 1.0 GB of disk space after unpacking
- An API key from a model provider of your choice (OpenAI, DeepSeek, Groq or Z.ai); the key is stored locally and calls go from your machine to that provider

## Installing

1. Download the current build from <https://artificumhub.com/download/>.
2. Verify it with the SHA-256 above or the manifest. Do not run an unsigned build you have not checked.
3. Unpack the zip into a folder of your choice. Keep Artificum.exe and the _internal folder together.
4. Run Artificum.exe. On first launch the setup guide asks for a model provider key.
5. The free core starts without a licence token. Pro is an optional one-time purchase inside the app.

## Verifying a download

Compare the file hash with the current release hash. In PowerShell:

    Get-FileHash .\Artificum_v1.0.35.zip -Algorithm SHA256

The result must match af960fbf1c841503695b16028ddac543b2c055f6ea4dfb025a483f3345d7d79c. You can also read the hash from <https://artificumhub.com/api/release/latest> or SHA256SUMS.txt. If it does not match, delete the file and download again.

## Antivirus and SmartScreen

The build is an unsigned PyInstaller package. Some antivirus engines may report generic machine-learning signatures for unsigned PyInstaller builds; these are not named malware families. Windows SmartScreen may show “unknown publisher” until a code-signing certificate is installed. Use the SHA-256 above to verify the file independently of the publisher prompt.

## Licence and refunds

The core app is free. Pro is a one-time upgrade, one payment per licence, one machine, no subscription and no automatic renewal. The licence is bound to one machine and can be reassigned once by writing to <hello@artificumhub.com>. Refund requests are handled case by case against the policy at <https://artificumhub.com/refund>; the binding terms are at <https://artificumhub.com/terms>.

## Publisher

| Field | Value |
| --- | --- |
| Registered name | 昌乐县柯基电子商务服务部 (Changle County Keji E-Commerce Service Department) |
| Business type | 个体工商户 (sole proprietorship) |
| Unified social credit code | 92370725MAKMHF8F0Q |
| Registered | 8 September 2026 |
| Registration authority | 昌乐县市场监督管理局 (Changle County Market Supervision Administration) |
| How the business operates | Online-only, no storefront: sold and delivered directly through artificumhub.com. Registered premises: Changle County, Weifang, Shandong, PRC |
| Contact | <hello@artificumhub.com> |

The registration can be checked independently at the National Enterprise Credit Information Publicity System (<https://www.gsxt.gov.cn>) using the credit code above.

## Reporting a problem

- Bugs and feature requests: open an issue using the templates.
- Security reports: see SECURITY.md — please do not open a public issue.
- Licence, refund and delivery problems: <hello@artificumhub.com> (answered within one business day).
