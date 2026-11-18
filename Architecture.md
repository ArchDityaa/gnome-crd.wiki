# Architecture

## Prinsip

Workflow YAML hanya berisi orkestrasi: trigger, cache, `env`, `if`, dan satu
pemanggilan skrip per step. Seluruh logika berada di `scripts/`, sedangkan isi
statis berada di `assets/`.

```
.github/workflows/<workflow>.yml
        │  run: bash "$GITHUB_WORKSPACE/scripts/<workflow>/NN-step.sh"
        ▼
scripts/<workflow>/NN-step.sh
        │  install -D ... "$REPO_ROOT/assets/<workflow>/..."
        ▼
assets/<workflow>/
```

## Peta workflow

### GNOME 24.04 — X11

- Workflow: [`gnome24.yml`](https://github.com/ArchDityaa/gnome-crd/blob/main/.github/workflows/gnome24.yml)
- Skrip: [`scripts/gnome24/`](https://github.com/ArchDityaa/gnome-crd/tree/main/scripts/gnome24)
- Aset: [`assets/gnome24/`](https://github.com/ArchDityaa/gnome-crd/tree/main/assets/gnome24)
- Session: `gnome-session` X11, device CRD `gnome`

### Cinnamon 26 — X11

- Workflow: [`cinnamon.yml`](https://github.com/ArchDityaa/gnome-crd/blob/main/.github/workflows/cinnamon.yml)
- Skrip: [`scripts/cinnamon/`](https://github.com/ArchDityaa/gnome-crd/tree/main/scripts/cinnamon)
- Aset: [`assets/cinnamon/`](https://github.com/ArchDityaa/gnome-crd/tree/main/assets/cinnamon)
- Session: `cinnamon-session` (Muffin), device CRD `cinnamon`

### GNOME 26 Wayland — BETA

- Workflow: [`gnome26-wayland-beta.yml`](https://github.com/ArchDityaa/gnome-crd/blob/main/.github/workflows/gnome26-wayland-beta.yml)
- Skrip: [`scripts/wayland/`](https://github.com/ArchDityaa/gnome-crd/tree/main/scripts/wayland)
- Aset: [`assets/wayland/`](https://github.com/ArchDityaa/gnome-crd/tree/main/assets/wayland)
- Session: GNOME Shell headless Wayland + `gnome-session` wrapper

## Alur step (ketiga varian)

1. **Persiapan** — timezone, tuning apt, hapus snap/needrestart, update paket.
2. **Instalasi desktop** — GNOME/Cinnamon + aplikasi (Chrome, VS Code,
   OpenCode, CRD).
3. **User & sesi** — buat user `runner`, izin KVM, konfigurasi
   `.chrome-remote-desktop-session`, unit systemd, dconf.
4. **Otorisasi** — form web lokal + Cloudflare quick tunnel, registrasi device.
5. **Verifikasi** — cek service, sesi, dan komponen utama.
6. **Keep Alive** — monitor sesi sampai batas 6 jam, restart host bila perlu.

Wayland menambahkan:

- `scripts/wayland/lib/logging.sh` — helper `step`, `run_quiet`, `ok`, `warn`,
  `fail`, `kv`.
- `14-capture-desktop-proof-diagnostik.sh` — rekam PNG/WebM + diagnostik
  PipeWire.
- `15-publish-job-summary.sh` — tabel status di tab Summary.

## Helper bersama

| File | Fungsi |
|---|---|
| `scripts/safe-upgrade.sh` | Pengganti `apt upgrade` agar sesi CRD tidak putus |
| `scripts/crd-web-auth.py` | Server form otorisasi (token, status, validasi perintah) |

Keduanya sengaja tidak berada di dalam direktori workflow karena dipakai oleh
ketiga varian.

## Aset per kategori

| Kategori | Contoh |
|---|---|
| `apt/` | `99-speed.conf`, pin `99-no-noto-heavy.pref`, `99-no-snap.pref` |
| `dconf/` | `99-crd-no-lock`, tema, animasi |
| `desktop/` | shortcut `.desktop` (SafeUpgrade, VSCode, dll.) |
| `session/` | template `.chrome-remote-desktop-session` |
| `autostart/` | `set-resolution.desktop`, `set-wallpaper.desktop` |
| `systemd/` | drop-in unit `chrome-remote-desktop@` dan GNOME Shell |
| `gnome-shell/` | ekstensi `force-animations@software-rendering` |

## CI

[`lint.yml`](https://github.com/ArchDityaa/gnome-crd/blob/main/.github/workflows/lint.yml)
menjalankan:

1. `actionlint` — struktur workflow + shellcheck untuk blok `run:`.
2. `yamllint` — semua YAML.
3. `bash -n` — sintaks seluruh `scripts/` dan `assets/`.
4. `shellcheck -x` — seluruh skrip, mengikuti file yang di-source.
