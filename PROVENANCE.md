# Provenance — Kujang X 6.18 (sweet)

Dokumen ini mencatat **asal-usul kode**, jenis kontribusi, dan atribusi untuk
Kujang X 6.18. Disusun sesuai *Panduan Etika Pengembangan Kujang Kernel*:
hormati pembuat kode, bedakan integrasi/porting/bug fix/tuning/karya orisinal,
dan jangan mengklaim lebih dari yang dikerjakan.

> Dokumen ini adalah praktik proyek, bukan nasihat hukum. Untuk kewajiban
> lisensi tertentu, baca teks lisensi komponen yang bersangkutan.

## 1. Rantai basis (upstream integration)

| Komponen | Sumber | Commit / Tag | Kategori | Atribusi |
|---|---|---|---|---|
| Android Common Kernel `android17-6.18-lts` (Linux `6.18.70`) | `https://android.googlesource.com/kernel/common` | `9a2b741e393318774a1b39b2dbc293e0415e9219` | Upstream integration | Google / AOSP, GPL-2.0 |
| Base sweet 6.18 (driver display, GPU, kamera, video, audio, modem, Wi-Fi, charging, boot services) | `https://github.com/ELEMENT-vortex/android_kernel_xiaomi_sweet` branch `sweet-6.18`, di-mirror ke `Kujang-Kernel/android_kernel_xiaomi_sweet-6.18@sweet-6.18` | `ecb4c2d1f` | Upstream integration + porting besar untuk sweet | **ELEMENT-vortex / @Element_0x**, GPL-2.0 — credit dipertahankan di `README.md` |
| Referensi perilaku audio/DTB/ramdisk saat investigasi jack 3,5 mm | Rilis `VORTEX-618-sweet-1.0-beta13` (`beta-20261230`) | `beta-20261230` | Analisis perbandingan (bukan kode yang disalin) | ELEMENT-vortex |

Semua header copyright dan pemberitahuan lisensi dari sumber di atas
**tidak dihapus**.

## 2. Komponen pihak ketiga yang diintegrasikan

| Komponen | Sumber | Commit / Tag | Kategori | Catatan integrasi |
|---|---|---|---|---|
| FinaSU kernel driver **v2.3.0** (versionCode `33493`) | `https://github.com/LyraVoid/FinaSU` | tag `v2.3.0` → commit `34e9932bf49b947e40475aea4b28d512b0a89777` | Upstream integration + adaptasi | `kernel/` (183 file) + `uapi/` disalin ke `drivers/kernelsu/`; `CONFIG_KSU=y`, `CONFIG_KSU_DYNAMIC_MANAGER=y`, `CONFIG_KSU_HOOK_TRACEPOINT=y`, `CONFIG_TRACEPOINTS=y`, `CONFIG_HEADERS_INSTALL=y`; `KSU_EXPECTED_SIZE=0x2cc`, `KSU_EXPECTED_HASH=2d89b50aaf1db013c2b6738f973f48b62ea21a3a8d7216bfec3521065d448458` (sertifikat manager FinaSU v2.3.0); version report `v2.3.0-33493` |
| Firmware Adreno 618 (7 file: `a615_zap.b00/b01/b02/elf/mdt`, `a618_gmu.bin`, `a630_sqe.fw`) | `https://github.com/Lafactorial/android_vendor_xiaomi_sweet2@lineage-23.1` (`proprietary/vendor/firmware`) | branch `lineage-23.1` | Binary vendor pihak ketiga | Diperlukan `sweet/build.sh` mode `full`; disimpan sebagai secret `FIRMWARE_TARB64`, **tidak** di-commit ke repo; hak milik Qualcomm/Xiaomi |

Manager FinaSU yang cocok: `FinaSU_v2.3.0_33493-release.apk` dari rilis
`LyraVoid/FinaSU@v2.3.0`.

## 3. Perubahan orisinal Kujang X (karya proyek ini)

| Perubahan | File / Lokasi | Commit | Alasan |
|---|---|---|---|
| Tangani `-EACCES` dari `pm_runtime_get_sync()` di thread IRQ regmap agar interrupt MBHC/jack tetap diproses saat runtime-PM slave SoundWire WCD9370 nonaktif | `drivers/base/regmap/regmap-irq.c` | `0338a2315` | Bug teramati di perangkat: `wcd9370-codec sdw:...: IRQ thread failed to resume: -13` → tidak ada event colok headset |
| Ekspos sensor termal sebagai hwmon agar suhu CPU terbaca di Device Info | `arch/arm64/configs/sweet_defconfig` (`CONFIG_HWMON=y`, `CONFIG_THERMAL_HWMON=y`) | `2b97a71df` | Suhu CPU tidak terbaca pada base upstream |
| Nonaktifkan watchdog `vx_red618` (LTE↔3G flip-flop) dari paket ZIP | `sweet/build.sh` | `c42a51334` | Sinyal tidak stabil karena layanan tersebut memindahkan jaringan sendiri |
| Identitas & bungkus Kujang X (bukan klaim kode kernel) | `sweet/build.sh`, `sweet/installer/update-binary`, `README.md`, `arch/arm64/configs/sweet_defconfig` | `ffdeb0d91` dan turunannya | `CONFIG_LOCALVERSION="-Kujang-X"`, `KBUILD_BUILD_USER=Kujang`, `KBUILD_BUILD_HOST=Kujang-Project`, banner ASCII KUJANG X, nama ZIP `Kujang-X-6.18*.zip`, workflow 4 varian |
| Perbaikan integrasi FinaSU built-in (include `uapi`, versi, signature manager, preinit runner) | `drivers/kernelsu/Kbuild`, `drivers/Makefile`, `drivers/Kconfig`, `sweet_defconfig`, `sweet/build.sh` | `6e7b6f942`, `9a55f54b5`, `2f53dc4a4`, `c72ec0607` | Adaptasi integrasi built-in ke tangkal 6.18 ini |
| Workflow build GitHub Actions (tanpa upload otomatis) | `.github/workflows/kujang-x-618.yml` | `fe3c9e9e2`, `6de9298bc` | `mode=kernel|full`, `rom=aosp|miui`, artefak manual |

## 4. Adaptasi / konfigurasi (bukan fitur baru)

- `sweet/ramdisk/services/vx_audio618/post-fs-data.sh` (`de0954476`): ACDB
  dibiarkan aktif secara default (opt-out `/data/adb/vortex/sin_acdb`) dan
  menambah alias `<path name="headset">` + `HPHL/HPHR Switch` pada rute
  `headphones`/`headset` untuk ROM vendor yang berbeda dari ColorOS/MIUI.
  **Ini adaptasi rute mixer, bukan penciptaan driver audio.**
- Display BC **dikembalikan persis ke upstream VORTEX** (`186b929c3`):
  `bc-60hz = 60 21`, `bc-90hz/120hz = 60 01`, `on-command = 60 21`.
  Percobaan unifikasi `60 19` (`c42a51334`) **di-revert** karena membuat
  120 Hz terlalu terang; `diff -q` DTS terhadap `sweet-6.18` = identik.

## 5. Riwayat & percobaan yang tidak dirilis

- Branch `kujang-x-6.18-display-signal` / `jack-detect` memuat BC `60 19`;
  run `53232850277` **dibatalkan**.
- Branch `kujang-x-6.18-kprofiles` (rencana port KProfiles + Vorpal) **belum
  digabung** ke branch uji ini.
- Tidak ada penghapusan riwayat git untuk tampak baru; branch uji dibuat
  dari `sweet-6.18` sehingga tetap terhubung ke upstream.

## 6. Catatan verifikasi build terakhir

- Run `53233705998` (branch `kujang-x-6.18-vortex-display`) → sukses.
- Artefak: `Kujang-X-6.18-VortexDisplay-Jack.zip` — MD5
  `f8c1d5ebb8e7ff0752661dbd826223a6`.
- Terverifikasi dari biner/ZIP: kernel `6.18.70-Kujang-X (Kujang@Kujang-Project)`,
  DTB BC sesuai upstream, string `v2.3.0-33493` + signature `0x2cc`,
  `vx_red618` = 0 entri.
- **Belum** terverifikasi di perangkat untuk: deteksi jack setelah patch
  `regmap-irq.c`, suhu di Device Info, kestabilan sinyal, dan performa GPU
  (`vx_servicios618`). Jangan mengklaimnya berfungsi sebelum diuji.

## 7. Kewajiban saat merilis

- Pertahankan kredit ELEMENT-vortex / @Element_0x dan AOSP / LyraVoid.
- Sertakan sumber kode sesuai kewajiban GPL-2.0.
- Changelog menyebut *integrasi / adaptasi / perbaikan / tuning* dengan jujur.
- Upload SourceForge dan Telegram **manual**, tidak otomatis.
