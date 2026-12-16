# How these files were made, and how to use them

Package: `tfm-nrf9151-prebuilt-ncs-lts-3.4`. See `README.md` for the contents and the blob table.

Status of this document: the **build** section is the exact procedure that produced the files. The
**use** section separates what was checked from what is a sketch. Nothing here has been run on
hardware, and no prebuilt-mode Zephyr integration exists yet, so section 3 is untested.

---

## 1. How the files were made

### 1.1 Inputs

| Item | Value |
|---|---|
| NCS | v3.4.3 (LTS). sdk-nrf `v3.4.3-12-g2b12de0c26`, sdk-zephyr `ncs-v3.4.3-50-g8e386eff46c`, sdk-trusted-firmware-m `ncs-v3.4.3` (c8e4fc8d79d2). Working trees clean. |
| Toolchain | Zephyr SDK 0.17.4, `arm-zephyr-eabi` GCC (`ZEPHYR_TOOLCHAIN_VARIANT=zephyr`) |
| Host | macOS, Python 3.13 in a throwaway venv (this Zephyr's CMake requires Python 3.12 or newer; 3.11 fails at configure time), CMake, Ninja, dtc |
| App used to drive the build | `nrf/samples/cellular/http_update/application_update` |

The application is only a vehicle. It supplies the FOTA configuration (`CONFIG_TFM_PROFILE_TYPE_MINIMAL=y`,
MCUboot through sysbuild), and the NCS build then builds TF-M with exactly that configuration. The TF-M
output is what was kept. The application image and MCUboot were discarded.

### 1.2 Environment

```sh
python3.13 -m venv venv
venv/bin/pip install west \
    -r zephyr/scripts/requirements.txt \
    -r nrf/scripts/requirements-build.txt \
    -r bootloader/mcuboot/scripts/requirements.txt

export PATH=$PWD/venv/bin:$PATH
export ZEPHYR_TOOLCHAIN_VARIANT=zephyr
export ZEPHYR_SDK_INSTALL_DIR=$HOME/zephyr-sdk-0.17.4
```

(`imgtool` is not pip-installed; TF-M finds it through the MCUboot scripts path.)

### 1.3 The six builds

Run from the `nrf/` directory of the workspace. `-p always` forces a pristine build.

```sh
APP=samples/cellular/http_update/application_update

# silent: TF-M logging off, no secure UART
west build -b nrf9151dk/nrf9151/ns  -d <out>/b_dk_silent   $APP --sysbuild -p always -- \
    -Dapplication_update_CONFIG_TFM_LOG_LEVEL_SILENCE=y
west build -b thingy91x/nrf9151/ns  -d <out>/b_t91x_silent $APP --sysbuild -p always -- \
    -Dapplication_update_CONFIG_TFM_LOG_LEVEL_SILENCE=y

# debug: defaults, i.e. TF-M logs on the secure UART (uart1)
west build -b nrf9151dk/nrf9151/ns  -d <out>/b_dk_debug    $APP --sysbuild -p always
west build -b thingy91x/nrf9151/ns  -d <out>/b_t91x_debug  $APP --sysbuild -p always

# debug, TF-M shares UART0 with the app (TF-M logs at boot and on fatal error only)
west build -b nrf9151dk/nrf9151/ns  -d <out>/b_dk_uart0    $APP --sysbuild -p always -- \
    -Dapplication_update_CONFIG_TFM_SECURE_UART0=y
west build -b thingy91x/nrf9151/ns  -d <out>/b_t91x_uart0  $APP --sysbuild -p always -- \
    -Dapplication_update_CONFIG_TFM_SECURE_UART0=y
```

Points that matter:

* With sysbuild, a plain `-DCONFIG_...` goes to sysbuild, not to the app. The `application_update_`
  prefix (the image name) passes the option to the app image, which is where TF-M's Kconfig lives.
* "Debug" means *release-size build with the secure UART enabled*. It is **not** the CMake Debug
  build type, which would need a 64 KB secure partition and a different layout. All six use `MinSizeRel`.
* `CONFIG_TFM_SECURE_UART0=y` selects UARTE0 as TF-M's UART. Because `uart0` is enabled in the NS
  Devicetree, Kconfig also turns on `TFM_SECURE_UART_SHARE_INSTANCE` (CMake sees
  `CONFIG_TFM_LOG_SHARE_UART=y`, `NRF_SECURE_UART_INSTANCE=0`). The `uart1` debug blobs do not have
  share mode, because `uart1` is disabled in the NS Devicetree.
* Layout comes from Devicetree (Partition Manager was not enabled in these builds):
  DK from `nrf/dts/samples/cellular/nrf91_bootloader_partitions.dtsi` + `nrf91_sram_partitions.dtsi`,
  Thingy:91 X from `nrf/boards/nordic/thingy91x/thingy91x_nrf9151_partition.dtsi`.
  The copies in each blob's `layout/` are the source files used.

### 1.4 What was taken from each build

All paths below are relative to `<out>/<build>/application_update/`.

| Package file | Source in the build |
|---|---|
| `bin/tfm_s.{hex,bin,elf,map}` | `tfm/bin/tfm_s.*` |
| `interface/` (include, src, lib) | `tfm/api_ns/interface/` (TF-M's `cmake --install` output) |
| `tfm_cmake_options.txt` | `tfm/CMakeCache.txt`, filtered to TF-M/Nordic options, host paths removed |
| `tfm_package.json` | resolved from `zephyr/.config` (Kconfig), `zephyr/edt.pickle` (Devicetree: partitions, SRAM split, `uart1` pins/baud), the `tfm_s.hex` address range, and `git` revisions of the source trees |
| `common/` | copied from sdk-nrf: `include/tfm/*.h`, `modules/trusted-firmware-m/{fault.c,tfm_ns_fault.h}`, `modules/trusted-firmware-m/tfm_boards/src/tfm_ioctl_ns_api.c`, license files |
| `SHA256SUMS` | `shasum -a 256` over every file in the package |

The assembly was done by a one-off Python script (not shipped, because it contains workstation paths).
The UART pins are decoded from the pinctrl `psels` values as `function = psel >> 24`,
`port = (psel >> 5) & 0xF`, `pin = psel & 0x1F`.

### 1.5 Checks done on the result

* All six builds completed. `tfm_s.bin` is 31468 B (silent) / 31632 B (every debug variant), under the 32256 B limit
  (0x8000 secure slot minus the 0x200 MCUboot header).
* `tfm_s.hex` starts at 0x10200 (DK) / 0x30200 (Thingy:91 X), i.e. slot start plus the MCUboot header,
  and the veneers in `s_veneers.o` sit at 0x17c01 / 0x37c01.
* `interface/` is byte-identical for all blobs of one layout (checked with `diff -rq`), and differs
  between the DK and Thingy:91 X layouts only in `s_veneers.o`. The UART choice lives in `bin/` and
  `tfm_cmake_options.txt`, not in the NS headers.
* `shasum -a 256 -c SHA256SUMS` passes. No host paths remain in the json/txt/md/c/h files.
  (`.elf` and `.map` still contain them.)

### 1.6 Reproducing or updating

Re-run 1.2 and 1.3 from the same revisions, then recompare against `SHA256SUMS`. Bit-identical output is
**not** guaranteed: the builds are not set up as reproducible (no `-ffile-prefix-map`, host-dependent
paths in the ELF). The `.bin`/`.hex` contain no host paths, so compare those first. For a release, rebuild
from the exact `v3.4.3` tags rather than the branch tips used here.

---

## 2. Choosing a blob

| Your board | Use |
|---|---|
| nRF9151 DK, or a board that uses the standard nRF91 sample layout (TF-M at 0x10000) | `silent-nrf9151dk` |
| nRF9151 DK and you need TF-M logs | `debug-nrf9151dk` (115200, TX P0.29, RX P0.28) |
| Thingy:91 X | `silent-thingy91x` |
| Thingy:91 X and you need TF-M logs | `debug-thingy91x` (**1000000 baud**, TX P0.05, RX P0.04) |
| nRF9151 DK, TF-M boot and fatal-error logs on the same UART as the app console (UART0) | `debug-share-uart0-nrf9151dk` (115200, TX P0.27, RX P0.26) |
| Thingy:91 X, same | `debug-share-uart0-thingy91x` (115200, TX P0.01, RX P0.00) |
| Any other layout or pinout | none of these; build TF-M from source |

Verify the package first: `shasum -a 256 -c SHA256SUMS`.

### Requirements the application must meet

These are baked into the blob. A mismatch does not produce a build error today. It produces a device
that faults or misconfigures the SPU, so check them by hand (compare with the blob's `tfm_package.json`
and `layout/*.dtsi`):

1. **Flash and RAM layout**: `slot0_s_partition`, `slot0_ns_partition`, `sram0_s`, `sram0_ns` start
   and size must equal the manifest. TF-M is linked at a fixed address and sets the SPU split from them.
2. **MCUboot header**: the secure image is built to follow a 0x200-byte MCUboot header, with the secure
   and NS images in one combined, signed slot (`TFM_MCUBOOT_IMAGE_NUMBER=1`).
3. **Kconfig on the NS side** consistent with the blob: minimal profile; crypto partition limited to RNG
   and hash; platform partition on; `TFM_ALLOW_NON_SECURE_RESET` and `TFM_ALLOW_NON_SECURE_FAULT_HANDLING`
   on (as built).
4. **`debug-<board>` blobs only**: the NS Devicetree must keep `uart1` disabled. TF-M owns UARTE1, so NS drivers,
   including modem trace over UART1, cannot use it. The terminal must be set to the blob's baud rate.
   (The existing NCS snippet `tfm-enable-share-uart` is for the source-built case. It only sets share
   mode on the default instance, `uart1`, which is disabled in these boards' NS Devicetree.)
5. **`debug-share-uart0-*` blobs only**: `uart0` must stay enabled in the NS Devicetree, with the
   same pinctrl and baud rate as in the manifest (the app's console on both boards). TF-M uses the UART
   only until it hands over to the app, and again if it reports a fatal error. In between, the app owns
   the UART. A fatal error takes the UART back, possibly while the app is mid-transfer, so that output
   may be garbled. This has not been tested on hardware. UARTE1 stays free for the app, e.g. modem
   trace.

---

## 3. Using the files in a build

**Important:** Zephyr's `modules/trusted-firmware-m/CMakeLists.txt` always builds TF-M itself
(`ExternalProject_Add(tfm)`). There is no prebuilt mode yet, so nothing consumes this package
automatically. The rest of this section lists what a consumer needs to provide. It is derived from reading
that CMake file and is **untested**.

### 3.1 What Zephyr consumes from a TF-M build

| Needed by Zephyr | From this package |
|---|---|
| `tfm` target with property `TFM_S_HEX_FILE` (and `_BIN_`/`_ELF_`) | `<blob>/bin/tfm_s.hex` etc. |
| Include path for generated NS headers (`TFM_INTERFACE_INCLUDE_DIR`) | `<blob>/interface/include` (the NCS build also adds an `interface/include/crypto_keys` path, which does not exist in these builds and can be ignored) |
| NS API sources, compiled into the app | `<blob>/interface/src/`: `tfm_platform_api.c`, `tfm_crypto_api.c`, `tfm_ioctl_core_ns_api.c`, `tfm_tz_psa_ns_api.c` |
| CMSE veneer library linked into the app | `<blob>/interface/lib/s_veneers.o` |
| Nordic platform ioctl API and fault glue | `common/src/tfm_ioctl_ns_api.c`, `common/src/fault.c`; include `common/include` and `common/include/tfm` |

Not needed from the package: `interface/src/os_wrapper/*` (Zephyr compiles its own
`modules/trusted-firmware-m/interface/interface.c` for that), and the NS reboot hook (provided by
sdk-nrf `lib/fatal_error/fatal_error.c`, because the blobs are built with
`TFM_PARTITION_PLATFORM_CUSTOM_REBOOT=y`). The PSA crypto client headers come from your crypto module
(nrf_security/Oberon or TF-PSA-Crypto), not from here.

### 3.2 Sketch of the integration (untested)

Replace the `ExternalProject_Add(tfm)` branch with an imported-style target that carries the same
properties, selected by a Kconfig choice, e.g.:

```cmake
set(TFM_PKG ${CMAKE_CURRENT_LIST_DIR}/../../tfm-nrf9151-prebuilt-ncs-lts-3.4)
set(TFM_BLOB ${TFM_PKG}/silent-nrf9151dk)           # pick per section 2

add_custom_target(tfm)                               # no-op: nothing to build
set_target_properties(tfm PROPERTIES
  TFM_S_HEX_FILE ${TFM_BLOB}/bin/tfm_s.hex
  TFM_S_BIN_FILE ${TFM_BLOB}/bin/tfm_s.bin
  TFM_S_ELF_FILE ${TFM_BLOB}/bin/tfm_s.elf)

zephyr_include_directories(${TFM_BLOB}/interface/include
                           ${TFM_PKG}/common/include ${TFM_PKG}/common/include/tfm)
zephyr_library_sources(${TFM_BLOB}/interface/src/tfm_platform_api.c
                       ${TFM_BLOB}/interface/src/tfm_crypto_api.c
                       ${TFM_BLOB}/interface/src/tfm_ioctl_core_ns_api.c
                       ${TFM_BLOB}/interface/src/tfm_tz_psa_ns_api.c
                       ${TFM_PKG}/common/src/tfm_ioctl_ns_api.c)
zephyr_library_link_libraries(${TFM_BLOB}/interface/lib/s_veneers.o)
```

The existing merge and sign logic in that file reads `$<TARGET_PROPERTY:tfm,TFM_S_HEX_FILE>`, so it
should work unchanged. With NCS sysbuild, signing and merging of the S+NS image is done in the sysbuild
flow, which also needs the matching hook. This is the unverified part. For a proper implementation, the
build should validate the application's Devicetree against `tfm_package.json` and fail on mismatch.

### 3.3 Using a blob without any build integration

The files are still useful as-is:

* **Flash for experiments**: `tfm_s.hex` is the unsigned secure image at the blob's address. To make it
  bootable under MCUboot it must be merged with the NS app and signed as one image, as the NCS build
  does.
* **Debugging**: load `tfm_s.elf` and `tfm_s.map` in the debugger to symbolise secure-world faults.
* **Reference**: `interface/` shows the exact NS API surface for this TF-M version, and `layout/` shows the
  partitioning the blob expects.

---

## 4. Known limitations

* Not tested on hardware and not consumed by a prebuilt-mode build.
* Valid only for the stated layouts. There is no "any board" blob: TF-M is linked at a fixed address.
* Debug blobs are tied to one board's pins and baud rate, and take UARTE1 away from the NS app.
* Built from branch tips past the `v3.4.3` tag (sdk-nrf +12, sdk-zephyr +50 commits).
* The build is not reproducible bit for bit, and the secure image is unsigned.
