# Verify the Artificum Windows installer

Download **Artificum_Setup.exe** from the [official Windows download page](https://artificumhub.com/download/). No extraction is needed. GitHub source archives contain documentation, not the application. The [Microsoft Store](https://apps.microsoft.com/detail/9PJTRQMDMP9P) distributes a separate, signed package.

Open PowerShell in the folder containing the installer and run:

```powershell
$file = Get-Item -LiteralPath '.\Artificum_Setup.exe' -ErrorAction Stop
$release = Invoke-RestMethod -Uri 'https://artificumhub.com/api/release/setup' -ErrorAction Stop
$digest = (Get-FileHash -LiteralPath $file.FullName -Algorithm SHA256 -ErrorAction Stop).Hash
if ($release.format -ne 'setup' -or $release.filename -ne $file.Name -or $file.Length -ne $release.size -or $digest -ne $release.sha256) {
    throw 'Installer does not match the current official manifest. Do not run it.'
}
"Installer matches the official Windows Setup release $($release.version)"
```

The check reads the file without running it. The standalone installer is unsigned: a checksum match verifies the downloaded bytes against the manifest, not the identity of a publisher. If Windows blocks the installer or the check fails, do not disable security. Check the current [official manifest](https://artificumhub.com/api/release/setup) in case a newer release appeared; download from the official page or use the [Store](https://apps.microsoft.com/detail/9PJTRQMDMP9P). For help, email <hello@artificumhub.com> and include only the version, size and digest, not account credentials, invoice files or verification codes.
