# Laporan analisis APK AetherSX2

## Identitas sampel

- Nama file: `xyz.aethersx2.android-alpha-2230-arm64-v8a-android60.apk`
- Versi yang terdeteksi dari string native: `AetherSX2 alpha-2230-gd92c50e77`
- ABI yang tersedia: `arm64-v8a`
- Library native utama: `lib/arm64-v8a/libemucore.so`
- Ukuran library native: sekitar 11.77 MB
- Ukuran `classes.dex`: sekitar 1.82 MB

## Temuan teknis

1. APK memiliki satu ABI native yang teridentifikasi, yaitu ARM64.
2. Library inti `libemucore.so` merupakan ELF64 little-endian untuk AArch64.
3. String di library menunjukkan jalur grafis Vulkan dan OpenGL, termasuk referensi shader untuk keduanya.
4. Ditemukan nama JNI terkait pengaturan, antara lain:
   - `initialize`
   - `applySettings`
   - `reloadGameSettings`
   - `getStringSettingValue`
   - `getBooleanSettingValue`
   - `getIntSettingValue`
   - `getFloatSettingValue`
   - `setDefaultSettings`
   - `toggleSoftwareRenderer`
   - `getDriverInfo`
5. Terdapat string yang berkaitan dengan renderer dan VU, termasuk `VU1 Interpreter` dan `InstantVU1`.
6. Ada string terkait penanganan GPU Mali. Keberadaan string tersebut menunjukkan adanya kode/teks untuk jalur kompatibilitas Mali, tetapi belum membuktikan performa optimal pada Mali-G52 MC2.

## Batas analisis saat ini

- DEX belum didekompilasi penuh menjadi kode Java/Kotlin.
- Belum ada pemetaan lengkap nama setting, nilai default, atau rentang nilainya.
- Belum dilakukan patch terhadap DEX atau library native.
- Belum dilakukan build ulang, signing, instalasi, atau pengujian runtime.
- Belum ada hasil benchmark FPS, frame pacing, suhu, konsumsi RAM, atau kompatibilitas game.

## Kesimpulan

Sampel adalah build ARM64 AetherSX2 alpha-2230 dengan mesin native yang memuat jalur Vulkan dan OpenGL. Temuan ini cukup untuk melanjutkan reverse engineering konfigurasi, tetapi belum cukup untuk menetapkan patch performa yang aman. Semua perubahan harus dibandingkan dengan APK asli dan diuji pada perangkat target.
