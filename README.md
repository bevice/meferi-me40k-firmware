# MEFERI ME40K ULTRALITE firmware

Community-preserved stock Android firmware snapshot for the **MEFERI ME40K ULTRALITE, Wi-Fi-only MediaTek variant**, collected from a working retail device via a read-only MTKClient session.

| Property | Value |
| --- | --- |
| SoC | MediaTek MT6765 / MT6762 |
| Product / board | `ME40M_EEA` / `mh19s23_xdnz_e78_wifionly` |
| Android device | `ME40K_M` |
| OS | Android 12 |
| Build | `ME40K_EN_RU_V01_M1_H03_25122611` |
| Active slot at capture | `b` |
| Boot image format | Android boot header v2 |
| Stock bootloader status | Locked, Verified Boot green |

## Downloads

See [Releases](https://github.com/bevice/meferi-me40k-firmware/releases). Download the `.7z` archive and open it with 7-Zip. Check the SHA-256 manifest before using an image. `boot_b.img` is also available individually for analysis or patching with Magisk.

## Contents

The archive contains selected firmware binaries from the active slot B, the logo image, and `super-slot-b.img`. The latter preserves the original 4 GiB partition size, logical partition metadata, and the active `product_b`, `system_b`, and `vendor_b` extents. Storage outside those active extents is zero-filled, including unused metadata padding. This preserves the active-slot OS contents while removing unallocated storage and stale image data. The inactive slot is not a validated bootable snapshot.

The stock boot image was read twice independently; the SHA-256 digests matched. AOSP `avbtool` verified the active-slot boot and DTBO hashes, the signed vbmeta structures, and the product, system, and vendor dm-verity hashtrees. The accompanying privacy report records the checks without exposing the original device identifiers.

## Compatibility and recovery

Use only with the exact MT6765 Wi-Fi-only hardware variant. ME40K products also exist with other processors and hardware configurations. This is a readback snapshot, not an official factory flashing package. Restoration of the archived binaries has not been tested. The partition map is provided for inspection; it is not an automated flash script. The stock `boot_b.img` is unmodified and can be inspected or patched using the [Magisk installation instructions](https://topjohnwu.github.io/Magisk/install).

For identification, use `fastboot getvar product` and `fastboot getvar current-slot`. Unlocking a bootloader normally erases user data; see the [AOSP bootloader documentation](https://source.android.com/docs/core/architecture/bootloader/locking_unlocking).

## Privacy and provenance

The public archive is created using an explicit firmware-partition allowlist. It omits `userdata`, RPMB, NVRAM/NVDATA, device configuration and calibration, security state, persistent storage, device-specific GPT, full eMMC boot regions and raw acquisition logs. The original complete device-specific backup is held privately. Only public stock firmware images and a sanitized active-slot super image are distributed here.

The images originate from MEFERI firmware. This repository is a community preservation effort and is not affiliated with or supported by MEFERI.

## По-русски

Стоковая прошивка MEFERI ME40K ULTRALITE на MT6765, Android 12, сборка `ME40K_EN_RU_V01_M1_H03_25122611`. Сохранена с рабочего ТСД в режиме чтения MTKClient. Публичный архив содержит выбранные системные образы активного слота B. Индивидуальные разделы устройства исключены. `boot_b.img` доступен отдельно; восстановление прошивки из архива пока не проверялось.


