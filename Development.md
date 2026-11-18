# Development

Panduan menambah atau mengubah step workflow tanpa membuat YAML kembali panjang.

## Struktur direktori

```
scripts/
├── gnome24/        # 1 skrip per step gnome24.yml (+ set-resolution.sh)
├── cinnamon/       # 1 skrip per step cinnamon.yml (+ set-resolution.sh)
├── wayland/        # 1 skrip per step gnome26-wayland-beta.yml
│   ├── lib/logging.sh
│   ├── gnome-session-wrapper.sh
│   ├── brightness.py
│   ├── proof-pipewire.py
│   └── publish-summary.py
├── crd-web-auth.py # server form otorisasi (helper bersama)
└── safe-upgrade.sh # helper anti-putus-sesi (helper bersama)

assets/
├── gnome24/        # apt pins, dconf, .desktop, session, ekstensi
├── cinnamon/       # apt pins, dconf, .desktop, session, autostart
└── wayland/        # apt pins, dconf, unit systemd, ekstensi
```

Aturan penting:

- Tidak ada skrip step yang dipakai bersama antar workflow. Duplikasi disengaja
  agar tiap varian bisa diubah independen.
- Helper yang memang lintas workflow hanya `scripts/safe-upgrade.sh` dan
  `scripts/crd-web-auth.py`.
- `scripts/wayland/lib/logging.sh` khusus Wayland.

## Konvensi skrip step

Nama file: `NN-nama-step.sh`, mengikuti urutan step di YAML.

Header wajib:

```bash
#!/usr/bin/env bash
# Extracted 1:1 from .github/workflows/<workflow>.yml -- step: <Nama Step>
set -euo pipefail

SCRIPT_DIR="$(cd -- "$(dirname -- "${BASH_SOURCE[0]}")" && pwd)"
REPO_ROOT="$(cd -- "$SCRIPT_DIR/../.." && pwd)"
```

- `set -euo pipefail` wajib untuk skrip step.
- `REPO_ROOT` dipakai untuk mengakses `assets/`.
- Jangan menambah `cd` global; gunakan path absolut dari `$REPO_ROOT`.
- Helper yang berjalan **di dalam sesi desktop** (mis. `set-resolution.sh`,
  `gnome-session-wrapper.sh`) tidak memakai `pipefail`; isinya dipertahankan
  seperti aslinya.

## Cara menambah step baru

1. Tambahkan step di workflow:

   ```yaml
   - name: Nama Step
     run: bash "$GITHUB_WORKSPACE/scripts/<workflow>/NN-nama-step.sh"
   ```

   Step yang butuh input tetap memakai `env:` seperti biasa.

2. Buat `scripts/<workflow>/NN-nama-step.sh` dengan header di atas.
3. Kalau butuh file statis (config, dconf, `.desktop`, unit systemd), taruh di
   `assets/<workflow>/...` dan pasang dengan:

   ```bash
   sudo install -D -m 0644 "$REPO_ROOT/assets/<workflow>/..." /tujuan/file
   ```

   Untuk file milik user runner:

   ```bash
   sudo install -D -m 0644 -o runner -g runner "$REPO_ROOT/assets/..." /home/runner/...
   ```

4. **Jangan** menulis heredoc di YAML atau di skrip. Pindahkan isinya ke aset.

## Template dengan placeholder

Template yang memuat UID runner tidak disimpan sebagai file jadi. Gunakan
placeholder lalu render dengan `sed`:

| Placeholder | Arti |
|---|---|
| `@RUNNER_UID@` | UID user `runner` |
| `@GNOME_SESSION_NAME@` | Nama sesi GNOME (`ubuntu`) |

Contoh:

```bash
sed -e "s|@RUNNER_UID@|$RUNNER_UID|g" \
  "$REPO_ROOT/assets/wayland/systemd/20-wayland-beta.conf.in" \
  | sudo tee /etc/systemd/system/chrome-remote-desktop@.service.d/20-wayland-beta.conf > /dev/null
```

## Validasi lokal

```bash
pip install yamllint
yamllint .
find scripts assets -name '*.sh' -print0 | xargs -0 shellcheck -x
python3 -m py_compile scripts/crd-web-auth.py scripts/wayland/*.py
actionlint -ignore SC2016 -ignore SC2034 -ignore SC2012 \
  -ignore 'label "ubuntu-26.04" is unknown'
```

`.shellcheckrc` sudah menonaktifkan temuan yang memang disengaja
(`SC2016`, `SC2034`, `SC2012`) dan mengatur `source-path=SCRIPTDIR`.

## Checklist PR

- [ ] YAML tetap ringkas (tidak ada heredoc / blok shell panjang)
- [ ] Skrip baru punya header + `set -euo pipefail`
- [ ] Aset baru berada di `assets/<workflow>/`
- [ ] `bash -n`, `shellcheck -x`, `yamllint`, `actionlint` lulus
- [ ] Menjalankan workflow terkait minimal sampai tahap instalasi/konfigurasi
