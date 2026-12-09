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
{"version":"v1.0.13","sha256":"b21934928f81d167aed5f7b15f9138d2fd601febcac3777f4e8de2516b903514","size":439727683,"notes":"...","releasedAt":"2026-12-09T17:39:30+08:00"}
```

## 2. Hash your file

```powershell
Get-FileHash .\Artificum_v1.0.13_Gumroad.zip -Algorithm SHA256
(Get-Item .\Artificum_v1.0.13_Gumroad.zip).Length
```

Both the hash and the byte count must match the manifest. A truncated download is the most
common reason for a mismatch — delete the file and download again.

## 3. Check the signature of the licence, not just the file

Activation tokens are Ed25519-signed. The desktop app verifies the signature against the
public key baked into the build, so a modified token is rejected at activation. The update
manifest is fetched over TLS from `artificumhub.com` and the downloaded archive is checked
against the `sha256` in that manifest before the updater runs it.

## 4. If the hash does not match

Do not run the file. Delete it, download again from the link in your purchase email, and
if it still mismatches write to <hello@artificumhub.com> with the hash you got.