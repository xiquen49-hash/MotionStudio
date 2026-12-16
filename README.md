# Motion Studio 0.1 (tahap 1)

Status: kode BELUM pernah dikompilasi, diuji, atau dicoba di HP. Unit test sudah ditulis tetapi belum dijalankan.
Android 10 ke atas. Tidak meminta izin penyimpanan (memakai pemilih file sistem dan MediaStore).

## Ada di tahap 1
Proyek (buat, cari, ubah nama, hapus, tersimpan otomatis), preset kanvas, import video/foto,
split, trim, urutkan, duplikat, hapus, rotate, flip, speed, volume, brightness/contrast/saturation,
ambil audio, undo/redo, zoom timeline, langkah per frame (33 ms), ekspor MP4 720p sampai 4K tanpa watermark.

## Belum ada
Multi-layer dan PiP, keyframe dan graph editor, efek visual lain, teks, transisi, mask, chroma key,
blending, shape/pen, parenting/group, waveform, beat detection, reverse, crop, resize bebas,
opacity, drag and drop.

## Batasan
- Warna di pratinjau bisa sedikit berbeda dari hasil ekspor.
- Ekspor berjalan selama layar editor terbuka.

## Build APK
GitHub: unggah seluruh isi folder ini (termasuk `.github`) ke repo baru, buka tab Actions,
jalankan "Build APK", lalu unduh artifact `MotionStudio-apk`.
Android Studio: Open folder ini, tunggu Gradle sync, Build > Build APK(s).

## Struktur
    app/src/main/java/com/motionstudio/app/
      MainActivity.kt   tema dan navigasi
      core/             logika timeline (murni Kotlin)
      data/             Room
      media/            import, ekspor Media3
      ui/               beranda, editor, pratinjau
    app/src/test/       unit test
    .github/workflows/  build APK otomatis

## Tahap berikutnya
2: layer, teks, PiP. 3: keyframe dan graph editor. 4: efek shader (OpenGL). 5: audio dan fitur lanjutan.
