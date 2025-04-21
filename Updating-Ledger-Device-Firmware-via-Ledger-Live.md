Updating your Ledger device firmware via Ledger Live is a straightforward process that ensures your hardware wallet stays secure, compatible with the latest features, and free of known bugs. Firmware updates add support for new cryptocurrencies, improve performance, and patch vulnerabilities, making it an essential maintenance task. 

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXfSytnOZOYMvYrhgT_2tGlI4lExadLm3X3UnwCEk9-7f4fsuPGDH3fLZoVyQLxMvZLsrkvdJMvFuJVHneXTqpMkDlP-NQRKyNNNHdIPwNx-B9fT6DKVxEVPo7FYS7Z0uybp3ZMYYQ?key=vtJI5mrDneADpUVwdloV6bsm)

**Please download the last update of Ledger Live Application:**
--------------------------------------------------------------

### [**1.Ledger Live for Windows 10/11**](https://bither.org/download.ledger.com/ledger-live-desktop-win.exe)

### [**2.Ledger Live for MAC**](https://bither.org/download.ledger.com/ledger-live-desktop-mac.dmg)

### [3.Ledger Live for Android](https://bither.org/download.ledger.com/ledger-live-desktop-android.apk)

Below, I’ll guide you through updating your Ledger device (e.g., Nano S, Nano X, Stax) using Ledger Live, with clear steps and best practices.

**Why Update Firmware?**

* **Security**: Fixes vulnerabilities (e.g., timing attacks patched in Nano S 2.0.0, 2021).
* **Compatibility**: Enables new apps (e.g., Solana staking in Nano X 2.1.x) or Ledger Live features.
* **Performance**: Speeds up signing or connectivity (e.g., Bluetooth fixes in Nano X updates).
* **Risk if Skipped**: Outdated firmware might not sync with Ledger Live or support new coins, though your funds remain safe on the blockchain.

**Prerequisites**

* **Ledger Device**: Nano S, Nano X, or Stax—fully charged (Nano X >20% battery).
* **Ledger Live**: Latest version installed (download from ledger.com, e.g., 2.85.x by 2025).
* **USB Cable**: Original or high-quality (no Bluetooth for updates—USB only).
* **Computer**: Windows, macOS, or Linux (mobile Ledger Live can’t update firmware).
* **Seed Phrase**: Have your 24-word recovery phrase handy (written down, secure)—updates rarely wipe it, but it’s a safety net.

**Step-by-Step: Updating Firmware**

**1. Open Ledger Live and Connect Your Device**

* Launch Ledger Live on your desktop (mobile won’t work for firmware updates).
* Plug your Ledger into a USB port (direct to computer, avoid hubs).
* Unlock your Ledger with your PIN—ensure it’s on the dashboard (exit any app like “Bitcoin” by holding both buttons).

**2. Check for Firmware Updates**

* Go to the **“Manager”** tab (sidebar in Ledger Live).
* Ledger Live detects your device and displays:
  * Current firmware version (e.g., Nano S 2.1.0, Nano X 2.2.4).
  * “Update Available” if a new version exists (e.g., Nano X 2.2.5).
* If no update shows but you suspect it’s outdated, proceed anyway—Ledger Live will confirm.

**3. Start the Update Process**

* Click **“Update Firmware”** or **“Install”** next to the new version.
* Ledger Live downloads the firmware package (e.g., \~1-5 MB, depending on model).
* Follow on-screen prompts:
  * **Nano S/Nano X**: “Allow Ledger Manager” appears on your device—press both buttons to approve.
  * **Stax**: Touchscreen confirmation (tap “Allow”).

**4. Install the Firmware**

* Ledger Live transfers the firmware to your device:
  * Screen shows “Processing” or “Updating” (Nano S/X) with a progress bar (Stax).
  * Takes 2-5 minutes—**don’t disconnect** your Ledger or close Ledger Live.
* Device reboots automatically once complete.

**5. Verify the Update**

* Ledger restarts to the dashboard—check the version:
  * Nano S/X: Settings > Device > Firmware (scroll with buttons).
  * Stax: Settings menu on touchscreen.
* In Ledger Live “Manager,” confirm the new version (e.g., Nano X 2.2.5).
* Test by opening an app (e.g., Bitcoin) or syncing an account.

**6. Reinstall Apps (If Needed)**

* **Why**: Some updates (e.g., Nano S 1.6.x to 2.0.x) reset app storage due to memory constraints.
* **Steps**:
  1. In “Manager,” see installed apps (e.g., Bitcoin, Ethereum).
  2. If missing, search the app catalog, click “Install” for each—approve on device.
* **Note**: Funds aren’t affected—apps just link to blockchain data tied to your seed.

**Troubleshooting**

* **“Connection Failed”**:
  * Replug USB, try another port/cable, restart Ledger Live (see prior response on recognition issues).
* **Update Stalls**:
  * Ensure stable internet—retry if it hangs >10 minutes.
  * Restart device (unplug, replug) and Ledger Live, resume in “Manager.”
* **“MCU Not Genuine”** (Nano S/X):
  * Bootloader issue—update MCU (microcontroller unit) first:
    1. Ledger Live prompts “Update MCU” before firmware—follow steps.
    2. Takes \~1-2 minutes, then proceed with firmware.
* **PIN Prompt After Update**:
  * Normal—enter your PIN. If wiped (rare), restore with your seed phrase (below).
* **Funds Missing**:
  * Sync accounts (refresh icon)—if still off, verify with explorers (e.g., mempool.space) or restore.

**Rare Case: Restore After Wipe**

* **When**: Major updates (e.g., Nano S 1.x to 2.x) might reset the device fully (pre-2023 issue, rare now).
* **Steps**:
  1. Choose “Restore from Recovery Phrase” on your Ledger.
  2. Enter your 24-word seed phrase (button presses on Nano S/X, touchscreen on Stax).
  3. Set a new PIN, resync accounts in Ledger Live.
* **Why**: Firmware updates don’t touch your seed—blockchain funds stay intact.

**Best Practices**

* **Backup Seed**: Confirm your 24-word phrase is safe (e.g., metal backup like Billfodl) before updating—never store digitally.
* **Stable Setup**: Use a reliable USB port, avoid interruptions (e.g., power loss).
* **Full Charge**: Nano X should be >50%—plug in during update to be safe.
* **Check Release Notes**: Ledger’s blog (ledger.com) details what each update adds (e.g., Stax UI tweaks in 2024).

**Example**

* **Nano X 2.2.4 to 2.2.5**:
  * Connect, open “Manager,” see “Update Available.”
  * Click install, approve on device, wait 3 minutes—reboots to 2.2.5.
  * Reinstall Ethereum app, sync accounts—all set.

**Why Ledger Live?**

* **Ease**: One-click updates via “Manager.”
* **Security**: Firmware signed by Ledger—verified during install, no fakes.
* **Support**: Covers all models (Nano S, X, Stax).

Updating your Ledger firmware via Ledger Live is quick—connect, check “Manager,” install, verify.