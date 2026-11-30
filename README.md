# RMK 

This repository contains RMK keyboard firmware configured for the Seeed Studio XIAO nRF52840 development board.

The configuration in [`keyboard.toml`](keyboard.toml) adjusts the board-specific pins:

- Matrix: row pins `P1_15`, `P1_14`, `P1_13`, `P1_12`; column pins `P0_04`, `P0_05`, `P1_11`
- RGB status LEDs: red `P0_26`, green `P0_30`, blue `P0_06`
- Battery sensing: ADC input `P0_31`, with divider values `510 / 1510`
- Charging status: `P0_17`, configured as low-active
- Battery-sense enable: `P0_14`, held low
- Battery charging current: `P0_13`, held low for 100 mA fast charging
- nRF52840 DC/DC mode: `dcdc_reg0 = false`, `dcdc_reg1 = true`
- Persistent storage: 128 KiB at flash address `0xA0000` (`32` sectors), reserved for keymap, BLE bonds, Vial state, and other persistent settings. It is fixed at this address to keep settings stable when RMK is upgraded and to avoid overlap with application code or the bootloader

RMK is a feature-rich and easy-to-use keyboard firmware.

## uf2 support

If you’re using the Adafruit_nRF52_Bootloader (pre-installed on the nice!nano), you’re in luck! This bootloader supports the .uf2 firmware format, which eliminates the need for a debugging probe to flash your firmware. RMK uses the `cargo-make` tool to generate .uf2 firmware, with the generation process defined in the `Makefile.toml`.

Follow these steps to generate and flash the .uf2 firmware with RMK:

1. Get `cargo-make` tool:
   ```shell
   cargo install --force cargo-make
   ```
2. Compile RMK and generates .uf2 firmware:
   ```shell
   cargo make uf2 --release
   ```
3. Flash

   - Put your board into bootloader mode. A USB drive will appear on your computer.
   - Drag and drop the generated .uf2 firmware file onto the USB drive. The RMK firmware will be automatically flashed onto your microcontroller.

   For additional details on entering bootloader mode and flashing firmware, refer to the [nice!nano documentation](https://nicekeyboards.com/docs/nice-nano/getting-started#flashing-firmware-and-bootloaders)

### Tips for nRF52840

Most nice!nano compatible boards have bootloader with SoftDevice pre-flashed. Since v0.7.x, RMK will remove old SoftDevice Bluetooth stack and replace it with its own. So if you want to rollback to v0.6.x, or switch to firmwares that use SoftDevice stack(for example, zmk), you will need to [re-flash the bootloader](https://nicekeyboards.com/docs/nice-nano/troubleshooting#my-nicenano-seems-to-be-acting-up-and-i-want-to-re-flash-the-bootloader).

### Additional notes

RMK defaults to USB-priority mode if a USB cable is connected. After flashing, remember to disconnect the USB cable, or [switch to BLE-priority mode](https://rmk.rs/docs/features/wireless.html#multiple-profile-support) by pressing User11(Switch Output) key.
