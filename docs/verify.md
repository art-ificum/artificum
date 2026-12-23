# Verify a Windows download

Download the complete ZIP from the [official download page](https://artificumhub.com/download/). The automatically generated GitHub source archives contain documentation. The in-app updater can also receive a different package for compatibility with older versions.

## Check the standard Windows ZIP

Open PowerShell in the download folder. If you renamed the ZIP, update the filename on the first line. This check reads the public [release manifest](https://artificumhub.com/api/release/latest) and compares the byte count and SHA-256. It does not execute or change the file.

```powershell
$file = Get-Item -LiteralPath '.\Artificum_Windows.zip' -ErrorAction Stop
$release = Invoke-RestMethod -Uri 'https://artificumhub.com/api/release/latest' -ErrorAction Stop
$digest = (Get-FileHash -LiteralPath $file.FullName -Algorithm SHA256 -ErrorAction Stop).Hash
if ($file.Length -ne $release.size -or $digest -ne $release.sha256) {
    throw 'The ZIP does not match the current Windows release. Stop and check the version.'
}
"ZIP matches the current Windows release $($release.version)"
```

The current Windows build is unsigned. A matching digest confirms consistency with the manifest. It does not establish publisher identity.

## If the file does not match

Keep the ZIP closed. A newer release may have appeared since your download. Check the live [release manifest](https://artificumhub.com/api/release/latest) and [official download page](https://artificumhub.com/download/) for the current version, byte count and SHA-256, or download the current ZIP again. GitHub release notes are historical and may lag behind the manifest. If the mismatch persists, send the version, byte count and digest to <hello@artificumhub.com>. Keep passwords, API keys and sign-in codes private.
