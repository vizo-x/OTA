# OTA unofficial tanzanite (Redmi Note 14 4G)

Repo ini menampung feed OTA unofficial untuk build Novan:

- `lunaris-tanzanite.json` — dibaca Updater LunarisAOSP
  (`lineage.updater.uri` di `lineage_tanzanite.mk`).
- `pixelos-tanzanite.json` — dibaca Updater PixelOS (`net.pixelos.ota`,
  URL dioverlay oleh `PixelOSUpdaterOverlayTanzanite`).
- `lunaris-tanzanite-changelog.md`, `pixelos-tanzanite-changelog.md` —
  changelog yang ditampilkan updater.

Zip ROM dihosting di PixelDrain; URL unduhan langsung
`https://pixeldrain.com/api/file/{id}` mendukung HTTP range request
sehingga streaming A/B OTA bisa jalan.

## Alur rilis tiap build

1. Build selesai dan terverifikasi (hash, signing keys Novan konsisten
   antar build — wajib, kalau tidak OTA ditolak).
2. Upload zip OTA ke PixelDrain, catat file ID-nya.
3. Buat entri JSON dari metadata zip:
   - Lunaris: array berisi `datetime`, `filename`, `sha256`, `size`,
     `url`, `type`, `version`, dan `ota_property_files`
     (offset/length payload dari `META-INF/com/android/metadata` di zip).
   - PixelOS: skema ketat — array berisi `datetime`, `files[0]`
     (`filename`, `os_patch_level`, `os_sdk_level`, `ota_property_files`,
     `sha256`, `size`, `url`), `type`, `version`. Ada alat
     `pixelos_feed.py` di source PixelOS untuk membuat/memvalidasi JSON
     langsung dari zip OTA.
   - `url` = `https://pixeldrain.com/api/file/{id}`.
4. Perbarui changelog ROM terkait, lalu push JSON + changelog ke repo
   ini (branch `main`). Updater di HP akan melihat build baru.
5. Full OTA saja (tanpa incremental delta).

## Catatan

- OTA hanya berfungsi mulai build yang sudah membawa konfigurasi ini,
  dan tidak bisa pindah antar ROM (Lunaris hanya menerima OTA Lunaris,
  PixelOS hanya PixelOS).
- Batasan PixelDrain gratis: unduhan 6 GB/IP/24 jam (setelah itu
  kecepatan diturunkan), file kedaluwarsa bila 60 hari tidak diunduh,
  dan hotlinking akun gratis tidak diizinkan (risiko captcha untuk
  pengunduh selain pemilik file).
