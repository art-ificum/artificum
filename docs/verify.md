# Verifying a download

Every release publishes three independent statements of the same fact:

1. `SHA256SUMS.txt` in this repository
2. the release note for that version
3. the live manifest at <https://artificumhub.com/api/release/latest>

## 1. Get the manifest

```powershell
curl.exe -s https://artificumhub.com/api/release/latest
```

```json
{"version":"v1.0.35","sha256":"af960fbf1c841503695b16028ddac543b2c055f6ea4dfb025a483f3345d7d79c","size":347387374,"notes":"v1.0.35 · 支付入口改为单按钮，新增支付方式页；修复桌面端支付接口被 Cloudflare 拦截","releasedAt":"2026-12-13T13:15:58+08:00"}
```

## 2. Hash your file

```powershell
Get-FileHash .\Artificum_v1.0.35.zip -Algorithm SHA256
(Get-Item .\Artificum_v1.0.35.zip).Length
```

Both the hash and the byte count must match the manifest. A truncated download is the most
common reason for a mismatch — delete the file and download again from
<https://artificumhub.com/download/>.

## 3. Check the signature of the licence, not just the file

Activation tokens are Ed25519-signed. The desktop app verifies the signature against the
public key baked into the build, so a modified token is rejected at activation. The update
manifest is fetched over TLS from `artificumhub.com` and the downloaded archive is checked
against the `sha256` in that manifest before the updater runs it.

## 4. If the hash does not match

Do not run the file. Delete it, download again from <https://artificumhub.com/download/>,
and if it still mismatches write to <hello@artificumhub.com> with the hash you got.
