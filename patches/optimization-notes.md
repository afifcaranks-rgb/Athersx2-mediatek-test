# Catatan optimasi dan rencana benchmark

## Target perangkat

- SoC: MediaTek Helio G85
- GPU: Mali-G52 MC2
- RAM: 4 GB
- ABI: ARM64

## Prinsip

Tidak ada satu preset yang paling cepat untuk seluruh katalog PS2. Beban CPU, jalur VU, efek grafis, resolusi, dan kompatibilitas berbeda antar-game. Karena itu, jangan menerapkan perubahan agresif secara global sebelum ada data.

## Baseline pengujian

1. Simpan APK dan konfigurasi asli sebagai baseline.
2. Catat versi game, BIOS, renderer, resolusi internal, speedhacks, dan semua opsi yang diubah.
3. Uji satu perubahan dalam satu waktu.
4. Jalankan urutan pengujian yang sama untuk baseline dan kandidat.
5. Catat FPS rata-rata, kestabilan frame pacing, audio, crash, suhu perangkat, dan penggunaan RAM.
6. Ulangi pengujian setelah perangkat kembali ke kondisi termal awal.

## Matriks renderer

Uji Vulkan dan OpenGL secara terpisah pada game yang sama. Jangan menganggap Vulkan selalu lebih cepat pada Mali-G52; hasil dapat berbeda menurut driver dan game.

## Prioritas reverse engineering

- Petakan nama setting yang dibaca oleh `applySettings` dan `reloadGameSettings`.
- Identifikasi nilai default dari `setDefaultSettings`.
- Telusuri opsi renderer, resolusi internal, VU, EE cycle, threading, dan texture/shader cache.
- Cocokkan hasil analisis DEX dengan perilaku runtime sebelum membuat patch.

## Kriteria menerima perubahan

Perubahan hanya diterima bila meningkatkan performa atau kompatibilitas pada pengujian yang relevan tanpa menyebabkan artefak grafis, audio rusak, crash, atau regresi besar pada game pembanding.

## Status

Belum ada nilai konfigurasi khusus Helio G85 yang tervalidasi. File ini adalah rencana pengujian, bukan preset siap pakai.
