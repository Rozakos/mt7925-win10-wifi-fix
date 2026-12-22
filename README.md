# MediaTek MT7925 Wi-Fi Fix for Windows 10

[![Latest release](https://img.shields.io/github/v/release/Rozakos/mt7925-win10-wifi-fix?label=download&sort=semver)](https://github.com/Rozakos/mt7925-win10-wifi-fix/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/Rozakos/mt7925-win10-wifi-fix/total)](https://github.com/Rozakos/mt7925-win10-wifi-fix/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
![Platform: Windows 10](https://img.shields.io/badge/platform-Windows%2010-0078D6)

**➡️ [Download the latest release](https://github.com/Rozakos/mt7925-win10-wifi-fix/releases/latest)** — extract the ZIP and double-click `Run-MT7925-GUI.bat`.

> **Using v1.0.0 or v1.1.0?** Their install step (step 3) stops with *"Unexpected error:
> parsing "DEV_@{Found=True; ..."* because of a script bug
> ([#1](https://github.com/Rozakos/mt7925-win10-wifi-fix/issues/1),
> [#2](https://github.com/Rozakos/mt7925-win10-wifi-fix/issues/2)). It is fixed in
> **v1.1.1**: download the latest release and run it again from where you left off.

Get the **MediaTek MT7925 Wi-Fi 7** adapter working on **Windows 10** when the laptop
shipped with **Windows 11-only drivers**, so the adapter fails to install.

> **Symptoms this fixes** (search keywords): MT7925 not working on Windows 10 ·
> "Network Controller" with a yellow **Code 28** (`CM_PROB_FAILED_INSTALL`) ·
> `netsh wlan show interfaces` says *"There is no wireless interface on the system"* ·
> no Wi-Fi after a Windows 10 install/downgrade · MediaTek MT7925 `Code 37`.

It works by patching the **in-box Windows 10 `mtkwl6ex` driver** to recognize *your*
board's PCI subsystem ID, re-signing it, removing the conflicting Windows 11 driver,
and installing it. See [`PROCEDURE.md`](PROCEDURE.md) for the full technical write-up
of why this happens and exactly what the tool does.

---

## Does this apply to me?

Open Device Manager. If you see an unknown **Network Controller** (Code 28), check its
hardware ID (Properties → Details → Hardware Ids). If it starts with:

```
PCI\VEN_14C3&DEV_7925
```

…then yes — this is the MediaTek MT7925, and this tool is for you. The part after
`SUBSYS_` is your OEM board variant; the tool detects it automatically, so it works on
any MT7925 laptop (Lenovo, HP, Dell, Asus, …), not just one model.

## Try this first: a newer driver without patching

Two people reported that a recent Dell package made the card work on Windows 10 without
this tool ([#5](https://github.com/Rozakos/mt7925-win10-wifi-fix/issues/5),
[#4](https://github.com/Rozakos/mt7925-win10-wifi-fix/pull/4)). It needs no test signing
and no Secure Boot change, so try it first:

1. Install a current MediaTek MT7925 Wi-Fi driver from your laptop maker, or
   [Dell's package 7TY65](https://www.dell.com/support/home/en-us/drivers/driversdetails?driverid=7ty65).
2. If the card still shows a warning, open **Device Manager**, right-click it and choose
   **Update driver → Browse my computer for drivers → Let me pick from a list of available
   drivers on my computer → Network adapters**.
3. Pick **MediaTek, Inc.** and **MediaTek Wi-Fi 7 MT7925 Wireless LAN Card**.

This is based on those two reports; we have not tested it on other boards. If the card
still does not start, use the tool below.

## Quick start (GUI — recommended)

1. Download/clone this repo.
2. Double-click **`Run-MT7925-GUI.bat`** and accept the UAC prompt.
3. Follow the on-screen banner — it always tells you the next step and won't let you do
   them out of order:

   | Step | What you do | Why |
   |------|-------------|-----|
   | 1 | **Disable Secure Boot** in BIOS/UEFI, then click **Re-check** | A self-signed driver can't load with Secure Boot on |
   | 2 | Click **Enable test signing**, then reboot | Lets the re-signed driver load |
   | 3 | Click **Patch & install** (~30 s) | Adds your subsystem, signs, removes the Win11 driver, installs |
   | 4 | Click **Disable test signing**, then reboot | Removes the "Test Mode" watermark; driver keeps working on its embedded Microsoft signature |
   | 5 | **Re-enable Secure Boot** in BIOS, then click **Re-check** | Back to full security |

   End state: **Secure Boot ON, test signing OFF, Wi-Fi working.**

   If you switch test signing on or off and haven't rebooted yet, the tool says so and
   offers **Restart now** instead of letting you continue too early.

> **BitLocker / device encryption:** changing Secure Boot can make Windows ask for your
> BitLocker recovery key at the next boot. Before step 1, make sure you have the key
> (https://account.microsoft.com/devices/recoverykey) or suspend BitLocker first
> (`manage-bde -protectors -disable C:` from an elevated prompt, and
> `manage-bde -protectors -enable C:` when you are done). The tool detects BitLocker on
> the Windows drive and warns you at the Secure Boot steps.

The tool can't change Secure Boot itself (no Windows program can — it's a firmware
setting, by design), so steps 1 and 5 are done in BIOS and the tool **verifies** them
for you with the **Re-check** button.

## Quick start (CLI alternative)

```powershell
# From an elevated PowerShell, with Secure Boot already OFF in BIOS:
powershell -ExecutionPolicy Bypass -File .\Fix-MT7925-WiFi.ps1
# It enables test signing and asks you to reboot; run it again to install.
```

Or double-click **`Run-Fix.bat`** (self-elevates).

## About the driver

This repo **does not include** MediaTek's driver binaries — they're proprietary. The
tool uses the **Windows 10 `mtkwl6ex` package already on your PC**, found under
`C:\Windows\System32\DriverStore\FileRepository\mtkwl6ex.inf_amd64_*`. If several
versions are there, it picks the newest one that lists the MT7925 (older `mtkwl6ex`
packages don't know this chip).

If no such package is present on your machine, install it first via **Settings →
Windows Update → Optional updates → Driver updates** (look for a MediaTek Wi-Fi entry),
or give the tool a folder containing it (`mtkwl6ex.inf` plus its `.sys`/`.dll`/`.dat`
files). Either copy that package into a folder named **`driver`** next to the scripts
(works for both the GUI and the CLI), or pass it to the CLI:

```powershell
.\Fix-MT7925-WiFi.ps1 -DriverSource "C:\path\to\mtkwl6ex"
```

## Troubleshooting

| What you see | What it means / what to do |
|--------------|----------------------------|
| *"Unexpected error: parsing "DEV_@{Found=True; ..."* | The v1.0.0/v1.1.0 script bug above: update to v1.1.1 or later. |
| *"Could not find a DEV_ anchor line in the INF"* | The driver folder you supplied (`driver` folder or `-DriverSource`) doesn't list the MT7925. Use a newer `mtkwl6ex` package. |
| *"No Windows 10 'mtkwl6ex' driver that supports the MT7925 was found"* | Get the driver first: see *About the driver*. |
| *"pnputil /add-driver exit code ..."* in the log | Windows refused or deferred the package; the lines under it are `pnputil`'s own explanation. Check that test signing is active (the tool shows it) and that you rebooted after enabling it. |
| *"The boot configuration data store could not be opened"* | Legacy BIOS PC where Windows was started through another boot loader (e.g. GRUB) or sits on a second disk, so it did not load its boot settings. The tool then looks for `\Boot\BCD` on every partition and changes it only when exactly one entry belongs to the running Windows. If it finds none, or several, it changes nothing: start Windows directly from its own disk (BIOS boot menu) and run the tool again. |
| *"Driver installed but device is not OK"* | Open Device Manager for the adapter's error code, and Event Viewer → System. Please include both in a compatibility report. |
| Wi-Fi works, then drops after a while | Not a known script problem. Try unchecking *Allow the computer to turn off this device to save power* (adapter → Power Management) and open an issue with your hardware ID and any Event Viewer errors. |

Both front-ends write a log next to the scripts (`MT7925-GUI-*.log` / `Fix-MT7925-*.log`);
the GUI's **Open log** button opens it. Redact your MAC/SSID before posting it.

## How it works (short version)

There are two MediaTek driver packages for this chip:

| Driver | Built for | Knows your `SUBSYS`? | Loads on Win10? |
|--------|-----------|----------------------|-----------------|
| `mtkwecx` (newer) | **Windows 11** | ✅ | ❌ (KMDF 1.33 wall) |
| `mtkwl6ex` (older) | **Windows 10** | ❌ | ✅ |

The Windows 11 driver knows your hardware but **cannot** run on Windows 10 (it needs
KMDF 1.33; Win10 only has 1.31, and there's no forward-compat). The Windows 10 driver
runs fine but doesn't list your subsystem. This tool adds your subsystem to the
Windows 10 driver — the one path that actually works. Full details in
[`PROCEDURE.md`](PROCEDURE.md).

## Repository layout

```
MT7925-Fix-GUI.ps1     Desktop GUI (WinForms wizard)
Run-MT7925-GUI.bat     Self-elevating launcher for the GUI
Fix-MT7925-WiFi.ps1    Command-line front-end
Run-Fix.bat            Self-elevating launcher for the CLI
engine/MT7925-Core.ps1 Shared engine (all logic; GUI and CLI both use it)
tests/Run-Tests.ps1    Unit tests (powershell -File tests\Run-Tests.ps1)
PROCEDURE.md           Full technical explanation and manual steps
TEST_STATUS.md         Verification notes (works with Secure Boot ON, test signing OFF)
```

## Requirements

- Windows 10 (x64) with the MediaTek MT7925 adapter
- Administrator rights
- The in-box `mtkwl6ex` Windows 10 driver available (see *About the driver*)
- Ability to change BIOS/UEFI settings (Secure Boot)

## Security notes

- The signing certificate's **private key is deleted** right after the driver catalog is
  signed, so nothing on your PC can be signed with it afterwards. Only the public
  certificate stays in the trusted stores. Upgrading from v1.0.0? Running v1.1.0 or
  later once removes the key v1.0.0 left behind; or delete it by hand: `certlm.msc` → Personal →
  Certificates → `MTKDriverCert` → Delete.
- Works on non-English Windows: driver and boot-option checks no longer depend on
  English command output.
- Since v1.1.2 the tool warns before the Secure Boot steps if the Windows drive is
  BitLocker-protected, so you can get your recovery key first.

## Tested boards

| Laptop | Subsystem | Result |
|--------|-----------|--------|
| Lenovo IdeaPad Slim 3 15ARP10 (83K7) | `SUBSYS_E0FF17AA` | Works (method done by hand) |
| HP ProBook 4 G1a | `SUBSYS_8C37103C` | Works (method done by hand, [#2](https://github.com/Rozakos/mt7925-win10-wifi-fix/issues/2)) |

The scripted install in v1.1.1 and later has not been confirmed on real hardware yet.
If you run it, please file a
[compatibility report](https://github.com/Rozakos/mt7925-win10-wifi-fix/issues/new/choose),
whether it worked or not.

## ⚠️ Disclaimer

This is an **unofficial workaround**, provided as-is with no warranty (see
[`LICENSE`](LICENSE)). It temporarily enables **test signing** and requires turning
**Secure Boot off** during install — both are restored by the end of the procedure.
You run it at your own risk. The officially supported fix for this hardware is to use
**Windows 11**. Not affiliated with or endorsed by MediaTek, Lenovo, or Microsoft.

## Contributing

Got it working on a different laptop (different `SUBSYS`)? Open an issue or PR noting
your model and hardware ID — it helps confirm the auto-detection works broadly.
