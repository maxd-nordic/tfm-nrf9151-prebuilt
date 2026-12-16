# tfm-nrf9151-prebuilt-ncs-lts-3.4

Prebuilt TF-M secure images (SPE) for the **nRF9151**, built from **nRF Connect SDK v3.4.3 (LTS)**,
plus the headers and sources the non-secure side needs to call into them.

All six blobs are the **same TF-M configuration**: Nordic *minimal* profile (RNG, hash, platform
services), single combined MCUboot image (`TFM_MCUBOOT_IMAGE_NUMBER=1`), CMake build type
`MinSizeRel`, non-secure reset and non-secure fault handling enabled. This is the configuration of
`samples/cellular/http_update/application_update` (the FOTA samples). They differ only in the flash layout and in how the secure UART is used:

| Blob | Flash layout (TF-M at) | Secure UART logging | For |
|---|---|---|---|
| `silent-nrf9151dk`   | 0x10000 (standard nRF91 sample layout) | none | nRF9151 DK, **and any nRF9151 board that uses this layout** |
| `silent-thingy91x`   | 0x30000 | none | Thingy:91 X |
| `debug-nrf9151dk`    | 0x10000 | `uart1`, P0.29 TX / P0.28 RX, 115200 | nRF9151 DK only |
| `debug-thingy91x`    | 0x30000 | `uart1`, P0.05 TX / P0.04 RX, **1000000 baud** | Thingy:91 X only |
| `debug-share-uart0-nrf9151dk` | 0x10000 | `uart0` **shared with the app**, P0.27 TX / P0.26 RX, 115200 | nRF9151 DK only |
| `debug-share-uart0-thingy91x` | 0x30000 | `uart0` **shared with the app**, P0.01 TX / P0.00 RX, 115200 | Thingy:91 X only |

Sizes: silent `tfm_s.bin` 31468 B, all debug variants 31632 B; limit is 0x7E00 = 32256 B (secure slot 0x8000 minus
the 0x200 MCUboot header).

## Read this before using a blob

* **"Board-independent" only holds within a layout.** TF-M is linked at a fixed address and sets up
  the SPU from the layout. The application's Devicetree must match the blob's `layout` (see each
  `tfm_package.json`; the source `.dtsi` files are in `layout/`). A silent blob is *not* usable on a
  board with a different secure-image address.
* **Debug blobs are pinned to a board's UART pins and baud rate**, compiled in from that board's
  pinctrl. The secure UART is not shared with the NS app (`uart1` must be disabled in the NS
  Devicetree, as both DK and Thingy:91 X do). Modem trace over UART1 is therefore not available with
  a `debug-<board>` blob.
* **`debug-share-uart0-*` blobs share UART0 with the application** (`CONFIG_TFM_SECURE_UART0`, which
  turns on `TFM_LOG_SHARE_UART`). TF-M uses the UART while booting, releases it to the NS side just
  before the NS app starts, and takes it back to print a fatal error. So you get boot and fatal-error
  logs only, no TF-M logging at run time, and the NS app must have `uart0` enabled (the opposite of
  the `uart1` blobs). `uart1` stays free for the app, e.g. for modem trace. The pins and baud rate
  of `uart0` are compiled in, so these are per board too.
* **Not integrated or tested.** These blobs were built and size/layout-checked, but not yet consumed by a
  prebuilt-mode Zephyr build, and not run on hardware. The Zephyr-side seam (an imported `tfm`
  target) does not exist yet.
* The `.elf`/`.map` files contain build-host paths. The `.bin`/`.hex` do not.
* The secure image is **unsigned**. Signing, merging with the NS app and MCUboot handling stay in
  the application build.

## Contents

```
common/                      Nordic NS-side glue (identical for all blobs)
  include/tfm/*.h            tfm_ioctl_api.h and friends (platform ioctl ABI)
  include/tfm_ns_fault.h
  src/tfm_ioctl_ns_api.c     NS side of platform ioctl service
  src/fault.c                NS handler for faults forwarded by TF-M
  LICENSES/
<blob>/
  bin/tfm_s.{hex,bin,elf,map}   secure image (hex is what gets merged/signed)
  interface/include/            generated NS headers (PSA client, tfm_platform_api.h, ...)
  interface/src/                generated NS API sources (crypto, platform, tz_psa_ns, os_wrapper)
  interface/lib/s_veneers.o     CMSE veneer import library: link into the NS app
  layout/*.dtsi                 Devicetree partitions the blob was built against
  tfm_package.json              manifest: layout, UART, config, hashes, provenance
  tfm_cmake_options.txt         effective TF-M CMake options (host paths removed)
HOWTO.md                      how the files were made and how to use them
SHA256SUMS
```

`interface/` is byte-identical for all blobs that share a layout (three blobs per board), and differs between layouts only in `s_veneers.o` (veneer addresses follow
the layout). It is kept per blob so each directory is self-contained.

## Integrating (what Zephyr's TF-M module consumes)

`zephyr/modules/trusted-firmware-m/CMakeLists.txt` takes exactly: `tfm_s.hex` (merge/sign),
`interface/include` (add to the include path), `interface/src/*.c` (compile into the app:
`tfm_platform_api.c`, `tfm_crypto_api.c`, `tfm_ioctl_core_ns_api.c`, `tfm_tz_psa_ns_api.c`; Zephyr
supplies its own OS wrapper, so `interface/src/os_wrapper/` is not used), and
`interface/lib/s_veneers.o` (link). See `HOWTO.md` for how the files were built and how to use them. Add
`common/include` + `common/src/tfm_ioctl_ns_api.c` for the Nordic platform ioctl API, and
`common/src/fault.c` when `TFM_ALLOW_NON_SECURE_FAULT_HANDLING` is used. The PSA crypto *client*
headers come from the crypto module (nrf_security/Oberon or TF-PSA-Crypto), not from this package.
NS reboot is implemented in sdk-nrf (`lib/fatal_error/fatal_error.c`), because the blobs are built with
`TFM_PARTITION_PLATFORM_CUSTOM_REBOOT=y`.

## Provenance

Built with Zephyr SDK 0.17.4 (arm-zephyr-eabi GCC) from sdk-trusted-firmware-m `ncs-v3.4.3`
(c8e4fc8d79d2), sdk-nrf `v3.4.3-12-g2b12de0c26` and sdk-zephyr `ncs-v3.4.3-50-g8e386eff46c`
(working trees clean). Full revisions are in each manifest. Verify with `shasum -a 256 -c SHA256SUMS`.
