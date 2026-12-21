<p align="center"><img src="assets/icon-256.png" width="112" height="112" alt="Artificum icon"></p>

# Artificum for Windows

Review invoices before they go into Excel. Start with five fictional invoices, flag a duplicate and a mismatched total, then export the three verified rows.

[Try the browser demo](https://artificumhub.com/?lang=en&utm_source=github&utm_medium=readme&utm_campaign=first_export#product-demo) · [Download for Windows 10/11 x64](https://artificumhub.com/download/?utm_source=github&utm_medium=readme&utm_campaign=first_export) · [Latest release notes](https://github.com/art-ificum/artificum/releases/latest)

This repository contains release documentation and issue tracking for a closed-source desktop application. Get the Windows app from the official download page. GitHub’s automatic source archives contain documentation only.

## What can I do with it?

| Start with | Produce |
| --- | --- |
| Invoice PDFs or photos | An Excel ledger and a list of items to review |
| Orders and payment records | A reconciliation report |
| A meeting recording | Minutes and assigned follow-ups |
| Repeated office tasks | A workflow you can run again |

## Install and verify

[Windows v1.0.14](https://github.com/art-ificum/artificum/releases/tag/windows-v1.0.14) was released on 2026-12-21. Earlier builds used a different numbering sequence. Use the release date and manifest to identify the latest download.

1. Download the Windows ZIP and open the [current release manifest](https://artificumhub.com/api/release/latest). Check the version, file size and SHA-256 for your download.
2. From the download folder, run the command below in PowerShell. If the digest differs, stop and check the release details. The current build is unsigned. A matching hash does not verify publisher identity.
3. Extract the entire ZIP. Keep `Artificum.exe` and `_internal` together.
4. Open `Artificum.exe`. Try the sample before signing in. Enter your email and the latest six-digit code to create or access your account.

```powershell
Get-FileHash .\Artificum_Windows.zip -Algorithm SHA256
```

## Free and Pro

Local invoice checks and Excel export are free and need no model key. Open **Subscription** from your profile for the current Pro offer. Pro currently costs US$19.90 once for lifetime access on up to three PCs, with periodic online verification and no automatic renewal.

Online AI requires your own API key. Your chosen provider receives relevant inputs and may charge for usage. Pro includes no model credits.

[Installation guide](https://artificumhub.com/docs/install/) · [Terms](https://artificumhub.com/terms) · [Refund policy](https://artificumhub.com/refund)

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
