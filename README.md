<p align="center"><img src="assets/icon-256.png" width="112" height="112" alt="Artificum icon"></p>

# Artificum for Windows

Artificum is a Windows AI office assistant for everyday work. Draft documents, organize spreadsheets, work with PDFs and turn meeting notes into action lists.

**[Check nine sample rows and export to Excel](https://artificumhub.com/merge/?utm_source=gh_orders_121&utm_medium=readme&utm_campaign=order_check_121)** · No sign-in or installation required.

Two stores sent overlapping CSV files. Which rows belong in the report?

| Order ID | What the files say | What goes into Excel |
| --- | --- | --- |
| 0002 | Both show the same $80 order | Keep one copy and flag the duplicate. |
| 0003 | One shows €25, the other €35 | Set both rows aside until someone confirms the amount. |
| Missing | One row has no order ID | Flag it for review. |

Select **Export Excel**. The **Merged** sheet has five rows. **Review** holds the other four. Open **All rows** to trace each entry to its original file and row number.

Click **Choose files** to check your own data. The browser processes your spreadsheets on your device. The sample is replaced and your original files stay unchanged.

[Turn meeting notes into a task list](https://artificumhub.com/?utm_source=github&utm_medium=readme&utm_campaign=meeting_actions#product-demo) · [Get Artificum for Windows](https://artificumhub.com/download/?utm_source=gh_orders_121&utm_medium=readme&utm_campaign=order_check_121) · [Verify the installer](https://artificumhub.com/api/release/setup)

This repository contains release documentation and issue tracking for a closed-source desktop application. Get the Windows app from the official download page. GitHub’s automatic source archives contain documentation only.

## What can I do with it?

| Start with | Produce |
| --- | --- |
| Sales reports from several branches | One workbook with matching records and source row numbers |
| Meeting notes | A list of tasks, owners and due dates |
| Invoice PDFs or photos | An Excel ledger and a list of items to review |
| A draft and its source material | A list of statements to double-check before sharing |
| Repeated office tasks | A workflow you can run again |

## Install Artificum for Windows

1. On the [official download page](https://artificumhub.com/download/?utm_source=github&utm_medium=readme&utm_campaign=windows_setup), choose the Windows installer. It downloads **Artificum_Setup.exe**. No manual extraction is needed.
2. Compare its size and SHA-256 with the [official Setup manifest](https://artificumhub.com/api/release/setup), following the [verification guide](docs/verify.md). The standalone installer is unsigned. If Windows blocks it or the hash does not match, stop and keep Windows security enabled. The [Microsoft Store](https://apps.microsoft.com/detail/9PJTRQMDMP9P) is a separately distributed, signed option.
3. Run the installer and open Artificum from Start. Preview the built-in sample without signing in. Sign in by email code to use your own files.

The website installer is **v1.2.1** for Windows 10/11 x64. The Microsoft Store has a separate release schedule. [Read the release notes](releases/windows-v1.2.1.md).

## Who follows up after the meeting?

In the [free meeting sample](https://artificumhub.com/?utm_source=github&utm_medium=readme&utm_campaign=meeting_actions#product-demo), nine items are out of stock. Lin will check inventory and Ning will confirm the new shipping date. Review the two tasks, choose **Run sample**, then **Export action CSV**. Open the file to see a task, owner and due date on each row. The sample uses fictional data.

## Free and Pro

Try the spreadsheet and meeting examples in your browser without signing in. In the Windows app, sign in to merge up to three files, three sheets and 1,000 rows per run for free. You can inspect duplicate groups before editing any source file.

For larger recurring jobs, Pro supports up to 60 files, 120 sheets and 50,000 rows per run, with reusable column mappings. A lifetime membership costs **US$19.90 once** for up to three PCs. There is no automatic renewal. Check the live offer in the app before you buy.

## AI and privacy

Spreadsheet matching runs locally without an AI key. For supported text and Office drafts, choose a model connection or opt in to Artificum Atlas. Atlas sends the task online to the operator's model and uses Waffo to review requests and replies. Even a local model connection can require an online content check. Keep sensitive details out of prompts and review generated drafts before use. Provider charges may apply if you use your own external API.

[Installation guide](https://artificumhub.com/docs/install/) · [Privacy](https://artificumhub.com/privacy) · [Terms](https://artificumhub.com/terms) · [Refund policy](https://artificumhub.com/refund)

## Publisher

| Field | Value |
| --- | --- |
| Registered name | 昌乐县柯基电子商务服务部 (Changle County Corgi E-Commerce Service Department) |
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
