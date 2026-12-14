# Lenovo IdeaPad 320-14IKB Hackintosh (OpenCore EFI)

Koleksi folder EFI berbasis **OpenCore** untuk menjalankan **macOS** (hingga **macOS Ventura**) pada laptop **Lenovo IdeaPad 320-14IKB** (platform Intel Kaby Lake).

---

## Spesifikasi Target & Konfigurasi Utama

| Komponen | Detail / Konfigurasi |
| --- | --- |
| **Model** | Lenovo IdeaPad 320-14IKB |
| **CPU / Platform** | Intel Core Gen ke-7 (Kaby Lake) |
| **iGPU** | Intel HD Graphics 620 (`WhateverGreen`, `AAPL,ig-platform-id` `0000C087` + spoof `device-id` `0x5916` untuk Ventura; `00001619` untuk pra-Ventura) |
| **dGPU** | Dinonaktifkan (`-wegnoegpu` pada build 0.8.7/0.9.2 jika tersedia dGPU; macOS menggunakan iGPU) |
| **Audio** | AppleALC (`layout-id = 20`) |
| **Wi-Fi & Bluetooth** | Intel Wireless (`AirportItlwm.kext`, `IntelBluetoothFirmware.kext`, `IntelBTPatcher.kext`, `BlueToolFixup.kext`) |
| **Ethernet** | Realtek RTL8111 (`RealtekRTL8111.kext`) |
| **Card Reader** | Realtek Card Reader (`RealtekCardReader.kext`, `RealtekCardReaderFriend.kext`) |
| **Touchpad & Keyboard** | ELAN I2C Touchpad (`VoodooI2C.kext`, `VoodooI2CELAN.kext`), PS2 Keyboard (`VoodooPS2Controller.kext`), `BrightnessKeys.kext`, `YogaSMC.kext` |
| **SMBIOS** | `MacBookPro14,1` |

---

## Daftar Versi EFI & Struktur Folder

| Folder EFI | Versi OpenCore & Keterangan |
| --- | --- |
| `Ventura/OC v 0.9.5 Fix Wifi - Bluetooth - Graphic/EFI` | **Rekomendasi terbaru** untuk macOS Ventura (OpenCore 0.9.5, perbaikan Wi-Fi, Bluetooth dengan `BlueToolFixup` + `IntelBTPatcher`, serta konfigurasi Intel HD Graphics 620). |
| `Ventura/EFI` | Build awal untuk macOS Ventura. |
| `0.9.2/EFI` | OpenCore 0.9.2 (untuk macOS pra-Ventura, termasuk `AudioDxe.efi`, `HoRNDIS.kext`, dan boot-arg `-wegnoegpu`). |
| `0.8.7/EFI` | OpenCore 0.8.7 (termasuk `AudioDxe.efi`, `HoRNDIS.kext`, dan boot-arg `-wegnoegpu`). |
| `EFI v0.7.2 Update Wifi+Bt Fix/` | Berisi sub-varian `0.7.2/`, `0.8.7/`, dan `0.8.7 V2 Kext Update/` dengan perbaikan Wi-Fi & Bluetooth. |
| `EFI V 0.7.2 Wifi_Bt not work/EFI` | Build awal OpenCore 0.7.2 (arsip, Wi-Fi & Bluetooth belum berfungsi). |

---

## Daftar Kext & ACPI SSDT Utama

Berikut ringkasan komponen pada build rekomendasi (`Ventura/OC v 0.9.5 Fix Wifi - Bluetooth - Graphic/EFI/OC/`):

### ACPI SSDT
- `SSDT-ALS0.aml`, `SSDT-DMAC.aml`, `SSDT-EC.aml`, `SSDT-GPRW.aml`
- `SSDT-I2C.aml`, `SSDT-IRQ.aml`, `SSDT-MCHC.aml`, `SSDT-MEM2.aml`
- `SSDT-PLUG.aml`, `SSDT-PMCR.aml`, `SSDT-PNLF.aml`, `SSDT-PS2-Map.aml`
- `SSDT-PTS.aml`, `SSDT-SBUS.aml`, `SSDT-USB.aml`, `SSDT-XOSI.aml`

### Kext Aktif
- **Core & Sensor**: `Lilu.kext`, `VirtualSMC.kext`, `SMCBatteryManager.kext`, `SMCLightSensor.kext`, `SMCProcessor.kext`, `YogaSMC.kext`, `ECEnabler.kext`
- **Grafis & Audio**: `WhateverGreen.kext`, `AppleALC.kext`
- **Jaringan & Bluetooth**: `AirportItlwm.kext`, `IntelBluetoothFirmware.kext`, `IntelBTPatcher.kext`, `BlueToolFixup.kext`, `RealtekRTL8111.kext`
- **Input & Card Reader**: `VoodooI2C.kext` (`VoodooGPIO`, `VoodooI2CServices`, `VoodooInput`), `VoodooI2CELAN.kext`, `VoodooPS2Controller.kext` (`VoodooPS2Keyboard`), `BrightnessKeys.kext`, `RealtekCardReader.kext`, `RealtekCardReaderFriend.kext`
- **System & Fixup**: `AHCIPortFixup.kext`, `CpuTscSync.kext`, `HibernationFixup.kext`, `NoTouchID.kext`, `RestrictEvents.kext`

> **Catatan:** `IntelBluetoothInjector.kext` sengaja dinonaktifkan pada build Ventura 0.9.5 karena perannya digantikan oleh `BlueToolFixup.kext`.

### Drivers
- `OpenRuntime.efi`, `OpenCanopy.efi`, `HFSPlus.efi` (serta `AudioDxe.efi` pada build `0.8.7` dan `0.9.2`).

---

## Pengaturan BIOS yang Disarankan

- **Disable**:
  - Secure Boot
  - Fast Boot
  - Intel SGX
  - Intel Platform Trust Technology (PTT)
  - VT-d *(atau biarkan boot-arg `dart=0` tetap aktif)*
- **Enable**:
  - SATA Mode: **AHCI**
  - Boot Mode: **UEFI**
  - USB Legacy / XHCI Hand-off *(jika tersedia di BIOS)*

---

## Cara Penggunaan

1. Pilih folder EFI sesuai versi macOS yang digunakan (disarankan `Ventura/OC v 0.9.5 Fix Wifi - Bluetooth - Graphic/EFI` untuk macOS Ventura).
2. Salin folder `EFI` tersebut ke partisi EFI pada USB installer atau disk internal.
3. **Wajib buat SMBIOS baru** menggunakan [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) dengan tipe `MacBookPro14,1`, lalu perbarui nilai `SystemSerialNumber`, `MLB`, `SystemUUID`, dan `ROM` di dalam `EFI/OC/config.plist` sebelum masuk ke Apple ID / iServices.
4. *(Opsional)* Hapus `-v` dari `NVRAM -> Add -> 7C436110-AB2A-4BBB-A880-FE41995C9F82 -> boot-args` jika ingin menonaktifkan mode verbose saat booting.
5. Lakukan **Reset NVRAM** pada menu OpenCore saat pertama kali boot atau setelah mengganti versi EFI.

---

## Catatan Penting & Disclaimer

- Konfigurasi ini disediakan apa adanya (*as-is*) tanpa jaminan apa pun.
- Selalu lakukan **backup** folder EFI yang sedang berjalan sebelum mencoba atau memperbarui konfigurasi baru.
- Jangan gunakan serial number / UUID bawaan secara bersamaan di perangkat lain; selalu generate SMBIOS unik Anda sendiri.

---

## Kredit & Referensi

- [Dortania OpenCore Install Guide](https://dortania.github.io/OpenCore-Install-Guide/)
- [Acidanthera](https://github.com/acidanthera) (`OpenCore`, `Lilu`, `VirtualSMC`, `WhateverGreen`, `AppleALC`, `VoodooPS2`, `BrcmPatchRAM` / `BlueToolFixup`, dll.)
- [OpenIntelWireless](https://github.com/OpenIntelWireless) (`AirportItlwm`, `IntelBluetoothFirmware`)
- [VoodooI2C](https://github.com/VoodooI2C/VoodooI2C)
- [Mieze](https://github.com/Mieze/RTL8111_driver_for_OS_X) (`RealtekRTL8111`)
- [0xFireWolf](https://github.com/0xFireWolf/RealtekCardReader) (`RealtekCardReader`)
- [zhen-zen](https://github.com/zhen-zen/YogaSMC) (`YogaSMC`)
