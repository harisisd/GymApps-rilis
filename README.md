# GymApps: rilis Android

Tempat mengunduh APK GymApps. Di sini hanya ada berkas rilis dan catatan versinya, tidak ada kode sumber.

Versi terbaru ada di halaman [Releases](https://github.com/harisisd/GymApps-rilis/releases).

## Berkas mana yang dipilih

| Berkas | Untuk |
| --- | --- |
| `...-arm64-v8a.apk` | Hampir semua ponsel Android masa kini. Pilih ini. |
| `...-universal.apk` | Semua jenis ponsel, ukurannya lebih besar. |
| `...-armeabi-v7a.apk` | Ponsel lama 32-bit. |
| `...-x86_64.apk` | Emulator. |

## Pembaruan

Mulai versi 2.3.1 aplikasi mengecek halaman rilis ini sendiri. Saat ada versi baru:

1. Kartu "Versi baru tersedia" muncul di Beranda. Bisa juga dicek dari Profil, baris "Pembaruan aplikasi".
2. Ketuk **Perbarui**, lalu **Unduh dan pasang**.
3. Pertama kali, Android meminta izin "pasang aplikasi tidak dikenal" untuk GymApps. Izinkan sekali saja.
4. Android menampilkan layar konfirmasi. Ketuk **Perbarui**.

Data latihan tidak hilang saat memperbarui.

Versi 2.3.0 dan sebelumnya belum punya fitur ini, jadi 2.3.1 dipasang manual satu kali dari halaman Releases.

## Mengecek keaslian berkas

Setiap rilis menyertakan `SHA256SUMS.txt`. Aplikasi mencocokkan sidik berkas itu sendiri sebelum membuka pemasang. Untuk mengecek manual di komputer:

```
sha256sum -c SHA256SUMS.txt
```

## Catatan

- Ini versi demo yang ditandatangani dengan kunci debug, bukan rilis Play Store.
- Android hanya mau memasang pembaruan yang tanda tangannya sama dengan versi yang sudah terpasang. Kalau ditolak, ekspor cadangan dari Profil, copot versi lama, lalu pasang versi baru.
