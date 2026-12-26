# Panduan Kontribusi — Learning C++

Terima kasih sudah berkontribusi atau merapikan repository **Learning C++**.

## Struktur Repository

- `visual-novel/` — *Mercusuar yang Menunggu* (C++ dan raylib)
- `bios-game/` — *Tangkap Bintang* (game pixel Legacy BIOS untuk QEMU)
- `hello-world/` — *Halo Dunia* (latihan kompilasi C++ dasar)
- `docs/` — panduan belajar pendukung

## Persiapan & Menjalankan Contoh

Buka folder utama `learning-cpp` di VS Code, lalu jalankan skrip lewat PowerShell:

```powershell
# Mercusuar yang Menunggu
powershell -NoProfile -ExecutionPolicy Bypass -File .\visual-novel\run.ps1

# Tangkap Bintang
powershell -NoProfile -ExecutionPolicy Bypass -File .\bios-game\run.ps1
```

Jika `g++` belum dikenali di terminal PowerShell, tambahkan MSYS2 ke `PATH` sesi saat ini:

```powershell
$env:Path = "C:\msys64\ucrt64\bin;$env:Path"
```

## Alur Kontribusi

1. Buat branch baru dari `main` dengan nama yang jelas (contoh: `docs/perjelas-build`, `fix/visual-novel-typo`).
2. Pastikan hasil build lokal di folder `out/` (serta file `*.exe`, `*.dll`, `*.o`, `*.img`) **tidak** ikut di-commit.
3. Buat Pull Request yang menjelaskan ringkasan perubahan, proyek yang terdampak, dan hasil uji jalankan/kompilasi.