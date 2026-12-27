# Cirrove Signed APT Repository (Ubuntu 24.04 `noble`, `amd64`)

Official signed APT update channel for [Cirrove](https://github.com/Dandiccf/cirrove) on Ubuntu 24.04 LTS (`noble`, `amd64`).

- **Repository URL:** `https://dandiccf.github.io/cirrove-apt`
- **OpenPGP Master Fingerprint:** `D97F2D9EBE1D724CD4594B5A39DF0708C1C8EFCE`
- **Signing Subkey Fingerprint:** `0418105DACA6B22797CB494EF7D0EBF505EF9C57`
- **Retained Releases:** `0.6.0-1` (`N`) and `0.5.1-1` (`N-1`)
- **Provenance:** Every staged `.deb` is verified against `Dandiccf/cirrove` GitHub OIDC Sigstore build attestations before repository signing.

## Installation (Ubuntu 24.04 LTS)

```bash
EXPECTED_FPR="D97F2D9EBE1D724CD4594B5A39DF0708C1C8EFCE"
tmp_dir=$(mktemp -d)
wget -qO "$tmp_dir/key.gpg" https://dandiccf.github.io/cirrove-apt/cirrove-archive-keyring.gpg

actual_fpr=$(gpg --homedir "$tmp_dir" --no-options --with-colons --show-keys "$tmp_dir/key.gpg" | awk -F: '$1 == "fpr" { print $10; exit }')
test "$actual_fpr" = "$EXPECTED_FPR" || { echo "Keyring fingerprint mismatch: got $actual_fpr" >&2; rm -rf "$tmp_dir"; exit 1; }
sudo install -o root -g root -m 0644 "$tmp_dir/key.gpg" /usr/share/keyrings/cirrove-archive-keyring.gpg
rm -rf "$tmp_dir"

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
