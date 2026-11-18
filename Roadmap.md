# Roadmap

Dokumen hidup. Urutan bukan janji tanggal; prioritas bisa berubah berdasarkan
hasil run dan masukan.

## Sedang berjalan

- **Validasi penuh GNOME 24.04** — run terakhir dihentikan setelah tahap
  instalasi (diasumsikan sukses karena Wayland lolos). Target: satu run penuh
  sampai `Verify Installation` di `main`.
- **Konsolidasi dokumentasi** — Wiki sebagai pintu masuk, detail tetap di
  `docs/` agar ikut review dan CI.

## Berikutnya

- **Panduan pengembangan di repo** — pindahkan inti halaman
  [Development](Development) ke `docs/development.md` supaya ikut version
  control dan PR review.
- **Peta arsitektur di repo** — ringkasan [Architecture](Architecture) menjadi
  `docs/architecture.md`.
- **Validasi Cinnamon 26** — run penuh (instalasi, sesi, registrasi, verify)
  di runner `ubuntu-26.04`.
- **Artefak bukti otomatis** — pastikan `desktop-proof.png/webm` selalu
  terunggah pada run Wayland dan tertaut di ringkasan.

## Ide / belum diprioritaskan

- Evaluasi deduplikasi skrip antar workflow bila biaya perawatan duplikasi
  mulai lebih besar dari manfaat independensi.
- Dukungan varian desktop lain (mis. XFCE/KDE) dengan pola direktori yang sama.
- Penjadwalan run berkala untuk mendeteksi perubahan upstream (driver, CRD,
  paket Ubuntu) lebih awal.
- Pemeriksaan markdown link (tautan mati) di CI.

## Kriteria selesai untuk perubahan workflow

1. `actionlint`, `yamllint`, `bash -n`, `shellcheck` lulus.
2. Tidak ada heredoc atau blok shell panjang di YAML.
3. Skrip step punya header + `set -euo pipefail`.
4. Minimal satu run nyata melewati tahap instalasi/konfigurasi.
5. Dokumentasi terkait diperbarui (README, `docs/`, atau Wiki).
