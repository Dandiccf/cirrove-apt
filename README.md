# Cirrove Signed APT Repository (Ubuntu 24.04 `noble`, `amd64`)

Official signed APT update channel for [Cirrove](https://github.com/Dandiccf/cirrove) on Ubuntu 24.04 LTS (`noble`, `amd64`).

- **Repository URL:** `https://dandiccf.github.io/cirrove-apt`
- **OpenPGP Master Fingerprint:** `D97F2D9EBE1D724CD4594B5A39DF0708C1C8EFCE`
- **Signing Subkey Fingerprint:** `0418105DACA6B22797CB494EF7D0EBF505EF9C57`
- **Provenance:** Every staged `.deb` is verified against `Dandiccf/cirrove` GitHub OIDC Sigstore build attestations before repository signing.

## Installation (Ubuntu 24.04 LTS)

```bash
EXPECTED_FPR="D97F2D9EBE1D724CD4594B5A39DF0708C1C8EFCE"
tmp_key=$(mktemp)
curl -fsSL https://dandiccf.github.io/cirrove-apt/cirrove-archive-keyring.gpg -o "$tmp_key"

actual_fpr=$(gpg --no-options --with-colons --show-keys "$tmp_key" | awk -F: '$1 == "fpr" { print $10; exit }')
test "$actual_fpr" = "$EXPECTED_FPR" || { echo "Keyring fingerprint mismatch: got $actual_fpr" >&2; rm -f "$tmp_key"; exit 1; }
sudo install -o root -g root -m 0644 "$tmp_key" /usr/share/keyrings/cirrove-archive-keyring.gpg
rm -f "$tmp_key"

sudo tee /etc/apt/sources.list.d/cirrove.sources >/dev/null <<'SOURCES'
Types: deb
URIs: https://dandiccf.github.io/cirrove-apt
Suites: noble
Components: main
Architectures: amd64
Signed-By: /usr/share/keyrings/cirrove-archive-keyring.gpg
SOURCES

sudo apt update
sudo apt install cirrove cirrove-desktop
```
