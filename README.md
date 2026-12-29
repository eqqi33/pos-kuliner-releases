# POS Kuliner Releases

Repositori distribusi publik untuk **POS Kuliner** (Android Kasir, Desktop Windows, & Android TV Layar Antrian) yang terhubung ke **In-App Self-Updater** dan **LAN Update Mirror**.

## Endpoint Manifest In-App Updater
- Manifest terbaru: `https://github.com/eqqi33/pos-kuliner-releases/releases/latest/download/version.json`

## Artefak per Rilis (`vX.Y.Z`)
Setiap GitHub Release memuat 4 file:
| Platform | Nama File | Keterangan |
|---|---|---|
| **Manifest** | `version.json` | Versi, URL unduhan, changelog, & SHA-256 wajib |
| **Desktop Windows (x64)** | `POS-Kuliner-Setup-v<ver>.exe` | Installer Inno Setup 6 (bundled JRE, silent upgrade) |
| **Android POS (`:app`)** | `pos-kuliner-v<ver>.apk` | Aplikasi kasir, denah, KDS, & LAN Server/Client |
| **Android TV (`:tv-display`)** | `pos-kuliner-tv-v<ver>.apk` | Aplikasi Layar Antrian TV Dine-Out (`LEANBACK_LAUNCHER`) |

## Rilis Terbaru (`v1.0.0`)
| File | Ukuran | SHA-256 |
|---|---|---|
| `POS-Kuliner-Setup-v1.0.0.exe` | 69.71 MB | `13827db48ebb930d5843111667ae7fd14f7fd51744541d0e6f02e323e25d791f` |
| `pos-kuliner-v1.0.0.apk` | 100.77 MB | `ec61d0501b1b7702d7a28d1d93b179cd2190a89540c8fcc56429ebed9c6a36e5` |
| `pos-kuliner-tv-v1.0.0.apk` | 12.11 MB | `181caeec89e3a2f493b56414fefc3649d1318cd4d88fa47205bea609156f8b1f` |

## Publikasi Otomatis dari Repo Source (`eqqi33/pos-kuliner`)
Workflow `.github/workflows/release.yml` di repo source otomatis membangun seluruh artefak & mempublikasikan GitHub Release ke repositori ini saat tag `v*` di-push (butuh Secret `RELEASE_REPO_TOKEN` dengan izin `Contents: Read & Write` pada `eqqi33/pos-kuliner-releases`, serta opsional `ANDROID_KEYSTORE_BASE64`, `ANDROID_KEYSTORE_PASSWORD`, `ANDROID_KEY_ALIAS`, `ANDROID_KEY_PASSWORD` untuk signed APK produksi).
