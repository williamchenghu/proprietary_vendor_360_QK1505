# Proprietary Vendor Blob Provenance (`360/QK1505` — LineageOS 21)

This repository contains the curated, Wi-Fi-only MSM8953 proprietary blob subset for the **360 N4S Snapdragon (`QK1505`)** targeting **LineageOS 21 (Android 14)** with `TARGET_COPY_OUT_VENDOR := system/vendor`.

## Upstream Pin

- **Upstream repository**: [`zeelog/proprietary_vendor_xiaomi`](https://github.com/zeelog/proprietary_vendor_xiaomi)
- **Upstream branch**: `lineage-21.0` (`mido/`)
- **Pinned commit SHA**: `d42c8f647fb46a088064cdfb9851484029662171`
- **Primary blob source**: Fairphone 3 Android 13 (`FP3-REL-6.A.030.0-gms-d57debf7-user`, Vendor Security Patch Level **`2024-08-05`**) + CAF `LA.UM.9.6.2.r1-04200-89xx.0` + stock QK1505 `6.0.020` `a506_zap.*` GPU firmware (`QIKU360` / `General QPSA attestation CA1`) + `onclite` thermal engine
- **Zero 2016 Android 6.0.1 `.so` binaries**: No legacy 360OS 2.0 / Android 6 shared libraries are mixed into this tree. Stock QK1505 board configuration files (`mixer_paths_mtp.xml`, `WCNSS_qcom_cfg.ini`, `sensor_def_qcomdev.conf`, `thermal-engine.conf`, `power_profile.xml`) live in `device/360/QK1505` (and on-device `/persist`, `/vendor/firmware_mnt`, `/vendor/dsp` partitions remain untouched).

## Payload Summary

- **Kept blobs**: `257` files, **`79.02 MiB`** (`250` `PRODUCT_COPY_FILES` + `7` Soong `Android.bp` prebuilts + 4 Adreno symlinks)
- **Dropped blobs**: `832` files, **`157.43 MiB`** removed from upstream `mido` (including 6 FastCV binaries, `14.71 MiB`)
- **ELF `DT_NEEDED` audit**: `0` kept ELF binaries/libraries reference any dropped `.so` library.
- **Manifest parity**: 100% — every entry in `QK1505-vendor.mk` and `Android.bp` exists under `proprietary/`, and every file under `proprietary/` is referenced.

## Kept Subsystem Groups

| Subsystem Group | Files | Size (MiB) | Purpose |
| --- | ---: | ---: | --- |
| ADSP - from FP3-REL-6.A.030.0-gms-d57debf7-user | 17 | 14.16 | Core MSM8953 / Wi-Fi-only stack |
| ADSP modules - from FP3-REL-6.A.030.0-gms-d57debf7-user | 7 | 2.47 | Core MSM8953 / Wi-Fi-only stack |
| Audio - from FP3-REL-6.A.030.0-gms-d57debf7-user | 14 | 0.77 | Core MSM8953 / Wi-Fi-only stack |
| Audio ACDB - from FP3-REL-6.A.030.0-gms-d57debf7-user | 8 | 1.99 | Core MSM8953 / Wi-Fi-only stack |
| Bluetooth - from FP3-REL-6.A.030.0-gms-d57debf7-user | 11 | 0.77 | Core MSM8953 / Wi-Fi-only stack |
| Charger - from LA.UM.9.6.2.r1-04200-89xx.0 | 1 | 0.24 | Core MSM8953 / Wi-Fi-only stack |
| DRM (Widevine) - from FP3-REL-6.A.030.0-gms-d57debf7-user | 4 | 2.30 | Best-effort non-blocking stack |
| DRM - from FP3-REL-6.A.030.0-gms-d57debf7-user | 15 | 0.38 | Core MSM8953 / Wi-Fi-only stack |
| FM Radio - from FP3-REL-6.A.030.0-gms-d57debf7-user | 1 | 0.11 | Core QTI daemons only (`rmt_storage`, `tftp_server`, `qrtr-ns`, `libmdmdetect`, `libsystem_health_mon`) |
| Gatekeeper - from FP3-REL-6.A.030.0-gms-d57debf7-user | 1 | 0.01 | Core MSM8953 / Wi-Fi-only stack |
| Graphics (shared deps) - from vendor/lib64 | 2 | 0.05 | Core MSM8953 / Wi-Fi-only stack |
| Graphics - Postprocessing - from FP3-REL-6.A.030.0-gms-d57debf7-user | 6 | 0.74 | Core MSM8953 / Wi-Fi-only stack |
| Graphics - SDM - from FP3-REL-6.A.030.0-gms-d57debf7-user | 12 | 1.56 | Core MSM8953 / Wi-Fi-only stack |
| Graphics - Vulkan - from FP3-REL-6.A.030.0-gms-d57debf7-user | 2 | 2.40 | Core MSM8953 / Wi-Fi-only stack |
| Graphics - from FP3-REL-6.A.030.0-gms-d57debf7-user | 28 | 42.11 | Core MSM8953 / Wi-Fi-only stack |
| Graphics firmware - from stock QK1505 6.0.020 (`QIKU360` / `General QPSA attestation CA1`) | 4 | 0.02 | Core MSM8953 / Wi-Fi-only stack (OEM-signed `a506_zap` required by QK1505 TrustZone) |
| Graphics firmware - from LA.UM.9.6.2.r1-04200-89xx.0 | 2 | 0.04 | Core MSM8953 / Wi-Fi-only stack |
| IRQ Balance - from LA.UM.9.6.2.r1-04200-89xx.0 | 2 | 0.03 | Core MSM8953 / Wi-Fi-only stack |
| Keystore - from FP3-REL-6.A.030.0-gms-d57debf7-user | 1 | 0.06 | Core MSM8953 / Wi-Fi-only stack |
| Listen - from FP3-REL-6.A.030.0-gms-d57debf7-user | 4 | 0.82 | Core MSM8953 / Wi-Fi-only stack |
| Media - from FP3-REL-6.A.030.0-gms-d57debf7-user | 21 | 2.61 | Best-effort non-blocking stack |
| Perf (configs) - from LA.UM.9.6.2.r1-04200-89xx.0 | 5 | 0.03 | Core MSM8953 / Wi-Fi-only stack |
| Perf - from LA.UM.9.6.2.r1-04200-89xx.0 | 17 | 0.65 | Core MSM8953 / Wi-Fi-only stack |
| Peripheral manager - from FP3-REL-6.A.030.0-gms-d57debf7-user | 3 | 0.12 | Core MSM8953 / Wi-Fi-only stack |
| Power-off alarm - from caymanslm | 6 | 0.17 | Core MSM8953 / Wi-Fi-only stack |
| Power-off charging daemon | 1 | 1.32 | Core MSM8953 / Wi-Fi-only stack |
| QMI (diag) - from FP3-REL-6.A.030.0-gms-d57debf7-user | 6 | 0.78 | Core MSM8953 / Wi-Fi-only stack |
| QMI (shared dependencies) - from FP3-REL-6.A.030.0-gms-d57debf7-user | 33 | 2.18 | Core MSM8953 / Wi-Fi-only stack |
| Radio - from FP3-REL-6.A.030.0-gms-d57debf7-user | 11 | 0.25 | Core QTI daemons only (`rmt_storage`, `tftp_server`, `qrtr-ns`, `libmdmdetect`, `libsystem_health_mon`) |
| Sensors - from FP3-REL-6.A.030.0-gms-d57debf7-user | 9 | 0.88 | Best-effort non-blocking stack |
| Thermal - from Onclite PKQ1.181021.001/V10.2.5.0.PFLCNXM | 3 | 10.32 | Core MSM8953 / Wi-Fi-only stack |
| Time services - from FP3-REL-6.A.030.0-gms-d57debf7-user | 4 | 0.07 | Core MSM8953 / Wi-Fi-only stack |
| Wi-Fi | 1 | 3.28 | Core MSM8953 / Wi-Fi-only stack |
| Wi-Fi - from FP3-REL-6.A.030.0-gms-d57debf7-user | 1 | 0.02 | Core MSM8953 / Wi-Fi-only stack |

## Dropped Subsystem Groups

| Subsystem Group | Files | Size (MiB) | Reason |
| --- | ---: | ---: | --- |
| ANT+ - from FP3-REL-6.A.030.0-gms-d57debf7-user | 2 | 0.14 | Out of Wi-Fi-only spare-device scope |
| CNE - from FP3-REL-6.A.030.0-gms-d57debf7-user | 39 | 6.89 | Out of Wi-Fi-only spare-device scope |
| Camera | 135 | 31.27 | Out of Wi-Fi-only spare-device scope |
| Camera - from Hydrogen 7.0/NRD90M/V10.3.2.0.NBCCNXM | 3 | 0.04 | Out of Wi-Fi-only spare-device scope |
| Camera - from Tissot PKQ1.180917.001.V10.0.24.0.PDHMIXM | 1 | 0.03 | Out of Wi-Fi-only spare-device scope |
| Camera actuators | 8 | 0.16 | Out of Wi-Fi-only spare-device scope |
| Camera chromatix | 392 | 20.52 | Out of Wi-Fi-only spare-device scope |
| Camera chromatix - from Tissot PKQ1.180917.001.V10.0.24.0.PDHMIXM | 23 | 1.24 | Out of Wi-Fi-only spare-device scope |
| Camera configs | 20 | 0.12 | Out of Wi-Fi-only spare-device scope |
| Camera firmware - from LA.UM.9.6.2.r1-04200-89xx.0 | 1 | 0.02 | Out of Wi-Fi-only spare-device scope |
| DPM - from FP3-REL-6.A.030.0-gms-d57debf7-user | 17 | 1.23 | Out of Wi-Fi-only spare-device scope |
| Fingerprint | 7 | 1.57 | Out of Wi-Fi-only spare-device scope |
| GPS - from FP3-REL-6.A.030.0-gms-d57debf7-user | 36 | 10.38 | Out of Wi-Fi-only spare-device scope |
| Media (Dolby) | 16 | 11.33 | Out of Wi-Fi-only spare-device scope |
| QC RIL - from FP3-REL-6.A.030.0-gms-d57debf7-user | 9 | 33.43 | Out of Wi-Fi-only spare-device scope |
| QMI (shared dependencies) - from FP3-REL-6.A.030.0-gms-d57debf7-user | 2 | 1.00 | Out of Wi-Fi-only spare-device scope |
| Radio (IMS VT) - from FP3-REL-6.A.030.0-gms-d57debf7-user | 20 | 4.27 | Out of Wi-Fi-only spare-device scope |
| Radio (IMS) - from FP3-REL-6.A.030.0-gms-d57debf7-user | 30 | 8.06 | Out of Wi-Fi-only spare-device scope |
| Radio - from FP3-REL-6.A.030.0-gms-d57debf7-user | 64 | 10.66 | Out of Wi-Fi-only spare-device scope |
| Radio - from Redmi/sweet_eea2/sweet:12/RKQ1.210614.002/V14.0.1.0.SHGEUXM:user/release-keys | 1 | 0.35 | Out of Wi-Fi-only spare-device scope |
