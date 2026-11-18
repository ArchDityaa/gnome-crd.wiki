# Decisions

Catatan keputusan desain (ringkas). Format: konteks → keputusan → konsekuensi.

## ADR-001 — Ekstraksi 1:1 per workflow

**Konteks:** tiga workflow besar berisi ribuan baris shell dan saling
menyalin. Ingin YAML ringkas tanpa mengubah perilaku.

**Keputusan:** setiap blok `run:` substantif dipindahkan apa adanya ke
`scripts/<workflow>/NN-step.sh`. Tidak ada skrip step yang dipakai bersama
antar workflow, meskipun isinya mirip.

**Konsekuensi:**

- (+) tiap varian bisa diubah tanpa memengaruhi yang lain; diff mudah ditelusuri.
- (+) paritas dengan versi lama bisa diverifikasi baris per baris.
- (−) ada duplikasi yang harus dijaga manual.

## ADR-002 — Isi statis masuk `assets/`

**Konteks:** heredoc di YAML sulit direview, tidak bisa di-lint, dan membuat
file workflow sangat panjang.

**Keputusan:** config apt, dconf, `.desktop`, template sesi, unit systemd, dan
ekstensi GNOME Shell disimpan sebagai file di `assets/<workflow>/`, lalu
dipasang dengan `install -D`.

**Konsekuensi:**

- (+) YAML ringkas; aset bisa dibuka/diedit seperti file biasa.
- (+) aset ikut `bash -n`/`shellcheck` bila berupa skrip.
- (−) perubahan aset harus menjaga path tujuan dan permission yang benar.

## ADR-003 — Template memakai placeholder

**Konteks:** sesi dan unit systemd membutuhkan UID user `runner`, yang baru
diketahui saat runtime.

**Keputusan:** file disimpan dengan placeholder `@RUNNER_UID@` dan
`@GNOME_SESSION_NAME@`, lalu dirender dengan `sed` saat dipasang.

**Konsekuensi:**

- (+) aset tetap statis dan aman direview.
- (−) rendering harus diuji saat mengubah template.

## ADR-004 — `.shellcheckrc` untuk temuan yang disengaja

**Konteks:** `SC2016` (literal `$`), `SC2034` (variabel warna/path tidak selalu
dipakai), dan `SC2012` (`ls` untuk menampilkan info) muncul terus dan sama
dengan ignore di `actionlint`.

**Keputusan:** disematkan di `.shellcheckrc`, ditambah
`external-sources=true` dan `source-path=SCRIPTDIR` agar `lib/logging.sh`
diikuti.

**Konsekuensi:**

- (+) CI dan lint lokal konsisten.
- (−) temuan tersebut tidak lagi terlihat; jangan menambah pengecualian baru
  tanpa alasan jelas.

## ADR-005 — Wiki sebagai pintu masuk

**Konteks:** Wiki GitHub terpisah dari repo: tidak ikut PR, CI, atau clone.
Dokumentasi teknis tetap butuh review.

**Keputusan:** Wiki dipakai sebagai halaman navigasi dan ringkasan; detail
teknis tetap di `docs/` dan README. Setiap halaman Wiki menautkan ke sumber di
repo.

**Konsekuensi:**

- (+) pengunjung punya titik masuk yang ramah.
- (−) isi Wiki bisa tertinggal; jaga tetap ringkas dan tautkan, jangan
  menduplikasi detail.
