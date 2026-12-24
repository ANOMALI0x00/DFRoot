<p align="center">
  <img src=".github/icon.png" width="96" />
</p>

# DFRoot [DirtyFrag (CVE-2026-43284)]

DFRoot is an Android rooting tool that exploits **CVE-2026-43284 (DirtyFrag)**, a kernel page-cache write primitive, to load a custom kernel module without requiring an unlocked bootloader. It is designed to be SU Manager agnostic and works with any KernelSU-compatible SU manager.

On the validated HONOR NIC-LX3, the newer **CVE-2026-98260** (POSIX CPU timer use-after-free) was used for the temporary-root stage with a kernel-specific profile. DFRoot was then used to load KernelSU-Next.

> **Fork:** [ANOMALI0x00/DFRoot](https://github.com/ANOMALI0x00/DFRoot)
>
> **Version:** 4.8 (`versionCode 408`)

## Developer

**ANOMALI0x00**: [https://github.com/ANOMALI0x00](https://github.com/ANOMALI0x00)

Original DFRoot by [diabl0w](https://github.com/diabl0w).

## Tested device and kernel

This fork has been validated on the following configuration:

| Item | Value |
| --- | --- |
| Device | HONOR NIC-LX3 (NIC-L43) |
| Android | 15 (MagicOS 9.0.0.253) |
| Kernel | `6.6.118-android15-8-g21be90ecfb5e-ab15480137-4k` |
| KMI | `android15-6.6` |
| Architecture | `arm64-v8a` |
| SU Manager | KernelSU-Next `v3.4.2 (33355-5)`, LKM (GKI2) |
| Bootloader / verity | Locked / enforcing (`verifiedbootstate=green`) |

The validated setup uses **Start at Boot** and **Auto Soft Reboot** in DFRoot. After a full reboot, DFRoot runs automatically from `BootReceiver`, loads KernelSU-Next, and root is active without modifying `boot`, `init_boot`, `vendor_boot`, or any other partition.

### Vulnerabilities used

| Vulnerability | CVE | Role |
| --- | --- | --- |
| POSIX CPU timer UAF | `CVE-2026-98260` | Temporary-root stage on HONOR NIC-LX3 with a kernel-derived profile |
| DirtyFrag (xfrm-ESP page-cache write) | `CVE-2026-43284` | DFRoot exploit chain used to load KernelSU-Next without unlocking the bootloader |

Other devices and kernels may work if their KMI is supported, but they have not been tested by this fork.

## Changes in this fork

### v4.8

- **Honor/Huawei boot logging compatibility.** Honor/Huawei reset the global `persist.log.tag` property to `S` on every boot, which suppresses the `init` logs used to trigger DFRoot's libc++ hook. DFRoot now checks the effective logging level for the `init` tag (`persist.log.tag.init`, then `log.tag.init`, then `persist.log.tag`) before aborting.
- **Clearer logging error.** If `init` logging is disabled, DFRoot reports the required per-tag override instead of only showing the generic developer-options error.
- **HONOR NIC-LX3 support validated.** Added and verified on HONOR NIC-LX3 (NIC-L43), Android 15, kernel `6.6.118-android15-8-g21be90ecfb5e-ab15480137-4k`.
- **Developer credit updated** for `ANOMALI0x00`.
- **Version bumped** to `4.8` (`versionCode 408`).
- **Newer CVE documented.** Added `CVE-2026-98260` to the validated HONOR workflow notes.

## Honor/Huawei boot logging

Honor/Huawei devices set `persist.log.tag=S` at boot even when Developer Options shows a log buffer size. The global value may be reset on every reboot, but a per-tag override persists:

```sh
adb shell setprop persist.log.tag.init I
```

This makes `init` logs pass the log filter while keeping the global level unchanged. DFRoot needs the `init` log path to fire its libc++ hook during boot.

Recommended DFRoot configuration on Honor/Huawei:

1. Install DFRoot 4.8 and select **KernelSU-Next** as the SU Manager.
2. Enable **Start at Boot** and **Auto Soft Reboot** in DFRoot settings.
3. Run the `setprop persist.log.tag.init I` command above once.
4. Tap **LAUNCH ROOT**.

For diagnostics, additional per-tag overrides can be useful:

```sh
adb shell setprop persist.log.tag.dfroot I
adb shell setprop persist.log.tag.KernelSU I
adb shell setprop persist.log.tag.ksud I
```

## Kernel support

Prebuilt LKMs are produced for the following KMI targets:

- `android12-5.10`
- `android13-5.10`
- `android13-5.15`
- `android14-5.15`
- `android14-6.1`
- `android15-6.6`
- `android16-6.12`
- `android17-6.18`

Validated in this fork: `android15-6.6` on kernel `6.6.118-android15-8-g21be90ecfb5e-ab15480137-4k`.

## Usage

> [!WARNING]
> Rooting and loading kernel modules can damage your device or cause data loss. Use at your own risk. You are responsible for your device.

1. Install [DFRoot 4.8](https://github.com/ANOMALI0x00/DFRoot/releases/latest).
2. Install a compatible SU Manager:
   - Samsung:
     - [diabl0w's KernelSU](https://github.com/diabl0w/KernelSU/releases/latest)
   - Other:
     - [KernelSU](https://github.com/tiann/KernelSU/releases/latest)
     - [KernelSU-Next](https://github.com/KernelSU-Next/KernelSU-Next/releases/latest)
     - [KowSU](https://github.com/KOWX712/KernelSU/releases/latest)
3. Open DFRoot, select your SU Manager, and tap **LAUNCH ROOT**.
4. On Honor/Huawei, apply the `persist.log.tag.init` override described above before enabling automatic boot.

If you have a custom KernelSU fork for a specific manufacturer, please open a pull request.

## Features

- Start at Boot
- Automatic soft reboot (if `late-load --soft-reboot` is supported by your SU Manager)
- RO partition protection
- Disable all KernelSU modules to recover from a broken module
- Shizuku not required; regain root without Wi-Fi

## FAQ

**Q: Log says patching failed and that my device isn't vulnerable**

A: Sorry, there is no fix. Either:
- Your device's kernel is too new
- Your device manufacturer backported the official mitigation
- [Accidental mitigation](https://github.com/V4bel/dirtyfrag/issues/23#issuecomment-4405314290) (typically seen on kernel 6.1)

**Q: Log says "SUCCESS" or "ksud exited with error", but I don't have root**

A: First, try disabling "Auto Soft Reboot" in DFRoot settings if you have it enabled. Otherwise see the upstream discussion: https://github.com/diabl0w/DFRoot/discussions/69

**Q: I installed a module and now I can't launch root without crashing**

A: Toggle "Disable KSU Modules" in DFRoot settings.

**Q: On Honor/Huawei, DFRoot says the log buffer is Off even though Developer Options shows a size, or Start at Boot fails after a reboot**

A: Honor/Huawei reset `persist.log.tag` to `S` on every boot, which suppresses the `init` logs used to trigger the libc++ hook. Enable the `init` tag explicitly; it persists across reboots:

```sh
adb shell setprop persist.log.tag.init I
```

**Q: I installed a module and have "Start at Boot" enabled and now I am bootlooping**

A: Typically Android will detect bootloops and boot you into Safe Mode. Otherwise, hold Volume Down during boot to enter Safe Mode. From there, disable "Start on Boot" and enable "Disable KSU Modules" in DFRoot settings, or uninstall DFRoot until the device stabilizes.

## How it works

The Android kernel decrypts AES-CBC ESP packets directly into the page cache of files open for `splice()`. By crafting `IV = AES_ECB_DEC(key, current_content) ⊕ desired_content`, any 16-byte-aligned block in a mapped shared library can be overwritten without write permission and without copy-on-write.

The exploit uses this primitive to patch shellcode into `libc++.so` in the kernel's page cache. The next privileged call to the hooked function runs the shellcode, which loads the custom kernel module via `insmod`.

### Exploit chain

1. **IpSec transform:** The app allocates a `UdpEncapsulationSocket` + SPI and builds an AES-CBC/HMAC-SHA256 ESP transform via `IpSecManager`.

2. **splicehelper → crash_dump64:** The splicehelper binary is spliced into `crash_dump64` via the CBC primitive. `crash_dump64` runs in the `crash_dump` SELinux domain (via exec label transition), which can open `vendor_file` labeled files. The splicehelper serves two modes: splice mode (pipe a 16-byte page chunk out to the parent for write) and read mode (`argv[3]="r"`, write 16 bytes of file content to a pipe fd for IV computation).

3. **dfroot.ko → vendor_file:** The kernel module is written via the crash_dump bridge into a `vendor_file`-labeled file.

4. **libc++ hook:** Shellcode is patched into `libc++.so` at `std::ostream::sentry::sentry()` (`_ZNSt3__113basic_ostreamIcNS_11char_traitsIcEEE6sentryC1ERS3_`). It fires when `init` logs, which is why the `init` log tag must be enabled on Honor/Huawei. Triggered by `createOrphanProcess()`: a double-fork leaves the grandchild adopted by PID 1; when `init` reaps the orphan, its main thread (tid=1) calls through the hooked function. The shellcode:
   - Checks `getuid()==0` and `gettid()==1`; returns immediately otherwise
   - Creates `/dev/df` as a one-shot mutex (`O_CREAT|O_EXCL`) to prevent re-entry
   - Clones a worker child (parent returns to `init` immediately)
   - The worker forks a grandchild; the grandchild writes `u:r:vendor_modprobe:s0` to `/proc/self/attr/exec` and execs `/vendor/bin/insmod <ko_target>`

5. **dfroot.ko init:** The kernel module is loaded by `insmod` in the `vendor_modprobe` SELinux domain:
   - Writes `false` to `selinux_state` (global permissive)
   - Bypasses DEFEX via kprobes (if applicable)
   - Calls `call_usermodehelper` to run the custom bootstrap code

6. **bootstrap.c:** Performs the required setup and launches the su daemon from the installed SU Manager.

## Building

```sh
make
```

The release workflow builds all LKMs and the signed APK:

- Push to `master` or `main` triggers the build.
- Pushing a `v*` tag creates a GitHub Release with `DFRoot_4.8.apk`.
- Release builds require the repository secrets `KEYSTORE`, `KEYSTORE_PASSWORD`, `KEY_ALIAS`, and `KEY_PASSWORD`.

## Credits

- Fork developer: [ANOMALI0x00](https://github.com/ANOMALI0x00)
- Original DFRoot: [diabl0w](https://github.com/diabl0w)
- Original PoC and various code: [lsposed/lspromise](https://github.com/lsposed/lspromise)
- SELinux permissive kernel modules and various code: [polygraphene/DFReroot](https://github.com/polygraphene/DFReroot)
- Unprivileged XFRM socket method: [combeng6th/DirtyInit](https://github.com/combeng6th/DirtyInit)

## License

Licensed under the GNU General Public License v2.0. See [LICENSE](LICENSE).
