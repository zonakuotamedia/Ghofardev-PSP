# Ghofardev PSP

Proyek static recompilation PSP jadi APK Android native, tanpa PPSSPP.
Satu game PSP diterjemahkan jadi kode native, dibungkus satu APK langsung main,
dengan tombol sentuh ala Ghofardev.

Status: **kerangka**. Launcher, pemilih ISO, layar game, dan tombol sentuh PSP
sudah ada. Mesin recomp per game belum terpasang, menunggu ISO game pertama
dari kopinya sendiri untuk dianalisis.

## Aturan penting

- Repo dan APK ini **tidak membawa data game apa pun**: tidak ada ISO, EBOOT,
  font firmware, tekstur, audio, atau save.
- Pemain memilih file ISO dari kopinya sendiri saat pertama buka aplikasi.
- Toolkit utama: [sp00nznet/psprecomp](https://github.com/sp00nznet/psprecomp)
  (MIT, C11, dipakai sebagai submodule per game). Lihat `docs/RENCANA.md`
  untuk alasan pemilihan dan perbandingan toolkit lain.
- Repo ini terpisah dari konverter Java (J2Droid-Bahasa-Indonesia). Jangan
  campur.

## Struktur

```
app/                  aplikasi Android (launcher + tombol sentuh)
  src/main/java/com/ghofardev/psp/
    MainActivity.java   layar utama, pemilih ISO, layar game
    PspInput.java       bitmask tombol PSP + analog
    NativeBridge.java   jembatan JNI ke runtime recomp (stub)
native/               titik integrasi runtime native (CMake + stub C++)
docs/RENCANA.md       keputusan toolkit, game pertama, roadmap
.github/workflows/    build APK otomatis di GitHub Actions
```

## Build

Push ke `main` atau jalankan workflow **Build Ghofardev PSP** manual di tab
Actions. Hasilnya `GhofardevPSP.apk` di artifact dan di release
`ghofardev-psp-latest`, jadi link download-nya tetap sama tiap build:

`https://github.com/zonakuotamedia/Ghofardev-PSP/releases/download/ghofardev-psp-latest/GhofardevPSP.apk`

Syarat HP: Android 8+, arm64, OpenGL ES 3.0. POCO M4 Pro (Helio G96,
Mali-G57, OpenGL ES 3.2) memenuhi syarat itu.

## Langkah berikutnya

1. Tentukan game pertama (rekomendasi: Monster Hunter Freedom Unite, lihat
   `docs/RENCANA.md`).
2. Analisis ISO kopinya sendiri dengan psprecomp, hasilkan kode C per game.
3. Pasang runtime native lewat `native/` + `NativeBridge`, sambungkan
   `PspInput` ke runtime.
4. Tes di HP, atur tombol custom per game, baru publish.
