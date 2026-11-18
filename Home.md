# RICH LINUX — GNOME + Chrome Remote Desktop

Menjalankan **desktop GNOME lengkap** di GitHub-hosted runner, lalu diakses dari
browser lewat **Chrome Remote Desktop** — tanpa install apa pun di komputer
sendiri.

Wiki ini adalah **pintu masuk dokumentasi pengembangan**. Detail teknis dan
panduan pengguna tetap berada di repo utama agar ikut version control, review
PR, dan CI.

## Mulai cepat

- [README (ID)](https://github.com/ArchDityaa/gnome-crd/blob/main/README.md)
- [README (EN)](https://github.com/ArchDityaa/gnome-crd/blob/main/README.en.md)
- [Troubleshooting](https://github.com/ArchDityaa/gnome-crd/blob/main/docs/troubleshooting.md)
- [FAQ](https://github.com/ArchDityaa/gnome-crd/blob/main/docs/faq.md)
- [GNOME 26 Wayland — terverifikasi](https://github.com/ArchDityaa/gnome-crd/blob/main/docs/wayland-crd.md)

## Varian workflow

| Workflow | Runner | Desktop | File |
|---|---|---|---|
| GNOME 24.04 | `ubuntu-24.04` | GNOME X11 | [`gnome24.yml`](https://github.com/ArchDityaa/gnome-crd/blob/main/.github/workflows/gnome24.yml) |
| Cinnamon 26 | `ubuntu-26.04` | Cinnamon X11 | [`cinnamon.yml`](https://github.com/ArchDityaa/gnome-crd/blob/main/.github/workflows/cinnamon.yml) |
| GNOME 26 Wayland (BETA) | `ubuntu-26.04` | GNOME Wayland | [`gnome26-wayland-beta.yml`](https://github.com/ArchDityaa/gnome-crd/blob/main/.github/workflows/gnome26-wayland-beta.yml) |

## Dokumentasi pengembangan

- **[Development](Development)** — konvensi skrip, aset, dan cara menambah step
- **[Architecture](Architecture)** — peta workflow → skrip → aset dan alur step
- **[Roadmap](Roadmap)** — rencana pengembangan berikutnya
- **[Decisions](Decisions)** — keputusan desain yang sudah diambil

## Prinsip

1. Workflow YAML tetap ringkas: satu step = satu skrip.
2. Isi statis disimpan di `assets/`, bukan heredoc di YAML.
3. Ekstraksi **1:1 per workflow**; tidak ada skrip step yang dipakai bersama.
4. Semua perubahan lewat PR dan divalidasi CI (`actionlint`, `yamllint`,
   `shellcheck`).
