# Artificum — desktop AI workforce for Windows

Artificum is a Windows desktop app that turns a folder of invoices into a reconciled
Excel ledger, and a meeting recording into minutes plus an action list. Everything runs
on your own machine: files are read locally and written to a folder you pick.

- Website: <https://artificumhub.com>
- Documentation: <https://artificumhub.com/docs/install/>
- Latest release: see [Releases](../../releases)
- Support: <hello@artificumhub.com>

This repository is the **public release and verification channel** for a commercial,
closed-source application. It contains release notes, checksums, verification
instructions and issue tracking. Application source code is not published here.

## What the app does

| Job | Input | Output |
| --- | --- | --- |
| Invoice ledger | a folder of invoices / receipts (images or PDF) | `invoice-ledger.xlsx` + a "to review" sheet for anything it could not read |
| Meeting minutes | an audio or video recording | `meeting-minutes.docx` + `actions.csv` |
| Documents | a prompt in the composer | `.docx` / `.xlsx` / `.pdf` / `.csv` written to your output folder |

22 roles ship in the box (owner, trade SOHO, accountant, and 19 more), plus a workflow
canvas for chaining steps. There is no cloud account and no subscription: one licence,
one machine.

## System requirements

- Windows 10 or 11, 64-bit
- ~1.0 GB of disk space after unpacking
- An API key from a model provider of your choice (OpenAI, DeepSeek, Groq or Z.ai);
  the key is stored locally and calls go from your machine to that provider

## Installing

1. Download the release zip from [Releases](../../releases).
2. Verify it — see [docs/verify.md](docs/verify.md). Never run an unsigned build you
   have not checked.
3. Unpack the zip into a folder of your choice. Keep `Artificum.exe` and the `_internal`
   folder together.
4. Run `Artificum.exe`. On first launch the setup guide asks for a model provider key.
5. Activate with the licence token from your purchase email.

Windows SmartScreen will show "unknown publisher" until a code-signing certificate is
installed. The expected hashes are published in `SHA256SUMS.txt` and in every release note
so the download can be checked independently of the publisher prompt.

## Verifying a download

```powershell
Get-FileHash .\Artificum_v1.0.27_Gumroad.zip -Algorithm SHA256
```

The result must match the `sha256` field returned by
<https://artificumhub.com/api/release/latest> and the value in that version's release note.
If it does not match, delete the file and download again.

## Antivirus

Every build is submitted to VirusTotal before it is published; the report link is added here
when the scan completes. The most recent full public scan is for v1.0.25:
<https://www.virustotal.com/gui/file/acc71eec0fa8e21027da417c94b055706d7cd91389b9c35cdf9830be078283b1>

65 read clean. The three that flag it - Bkav (`W32.Malware.D8B14189`), CrowdStrike
(`win/malicious_confidence_70% (D)`) and APEX (`Malicious`) - are matching the generic
machine-learning signature for an unsigned PyInstaller build, not a named malware family.
The remaining engines timed out or could not parse the file.

The build carries correct version metadata (ProductName, CompanyName, FileVersion)
and is not UPX-packed. The fix is a code-signing certificate; until then the SHA-256 above
is the verification path.

## Licence and refunds

Commercial licence: one payment per licence, one machine, no subscription and no automatic
renewal. The licence is bound to one machine and can be reassigned once by writing to
<hello@artificumhub.com>. Refund requests are handled case by case against the policy at
<https://artificumhub.com/refund>; the binding terms are at <https://artificumhub.com/terms>.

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

The registration can be checked independently at the National Enterprise Credit
Information Publicity System (<https://www.gsxt.gov.cn>) using the credit code above.

## Reporting a problem

- Bugs and feature requests: open an issue using the templates.
- Security reports: see [SECURITY.md](SECURITY.md) — please do not open a public issue.
- Licence, refund and delivery problems: <hello@artificumhub.com> (answered within one
  business day).