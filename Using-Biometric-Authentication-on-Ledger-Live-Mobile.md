Using biometric authentication with Ledger Live on mobile devices (iOS and Android) enhances convenience and security by allowing you to unlock the app using your device’s built-in biometric features—such as Face ID on iOS or fingerprint recognition on Android—instead of relying solely on your phone’s lock screen PIN or password.

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXejgOC_Wto0pyPNgmZOIF0VCi4H0s-Ym9OJdT7ypBs8KRBgKl9Q2G6g-jXTvB43skIB8TNqWBFXaYjnKijmnxTs75smc9MYelogHFkha0xve54PNRaaQ8ltGcAURhue-gVggx20nKMDBqUf7v5XO0Q?key=fL6r-dM8_b0TtCqyLXPQDBJV)

Ledger Live Mobile does not natively implement its own app-specific biometric authentication layer (e.g., a dedicated Face ID prompt to open the app). Instead, it leverages your device’s system-level biometric security to protect access indirectly, ensuring that your cryptocurrency management remains tied to the hardware security of your Ledger wallet (Nano S Plus, Nano X, Flex, or Stax). 

**Please download the last update of Ledger Live Application:**
--------------------------------------------------------------

### [**1.Ledger Live for Windows 10/11**](https://bither.org/download.ledger.com/ledger-live-desktop-win.exe)

### [**2.Ledger Live for MAC**](https://bither.org/download.ledger.com/ledger-live-desktop-mac.dmg)

### [3.Ledger Live for Android](https://bither.org/download.ledger.com/ledger-live-desktop-android.apk)

Below, I’ll guide you through how biometric authentication works with Ledger Live on mobile, how to set it up, and what to expect.

**How Biometric Authentication Works with Ledger Live Mobile**

* **No App-Specific Biometrics**: Unlike some apps (e.g., banking apps with their own Face ID prompts), Ledger Live Mobile doesn’t have a built-in biometric authentication option within its settings. It relies on your device’s lock screen security (e.g., Face ID, Touch ID, or fingerprint) to restrict access to the app when your phone is locked.
* **Ledger Security**: Biometrics protect the app’s entry point, but all sensitive operations (e.g., sending funds) still require your Ledger device for transaction signing—biometrics don’t replace your Ledger PIN or recovery phrase.
* **iOS vs. Android**: Both platforms support biometric unlocking of the device, which indirectly secures Ledger Live:
  * **iOS**: Face ID (iPhone X and later) or Touch ID (older models).
  * **Android**: Fingerprint (most devices) or face recognition (some models, less secure than iOS Face ID).

**What You’ll Need**

* A Ledger hardware wallet (initialized with a recovery phrase and PIN).
* Ledger Live Mobile installed and updated (e.g., version 3.6.0 or newer):
  * **iOS**: 13 or later—from the App Store.
  * **Android**: 8 (Oreo) or later—from Google Play Store.
* A mobile device with biometric hardware:
  * iOS: iPhone/iPad with Face ID or Touch ID.
  * Android: Device with a fingerprint sensor or facial recognition (varies by model).
* Biometric authentication enabled on your device.

**Step-by-Step Guide to Using Biometrics with Ledger Live Mobile**

**Step 1: Enable Biometric Authentication on Your Device**

* **iOS**:
  1. Open **Settings** > **Face ID & Passcode** (or **Touch ID & Passcode** on older models).
  2. Enter your device passcode.
  3. Tap **Set Up Face ID** (or **Add a Fingerprint**):
     * Face ID: Follow prompts to scan your face—position it in the frame, move your head slowly.
     * Touch ID: Place your finger on the home button repeatedly until complete.
  4. Toggle **iPhone Unlock** (or **iPad Unlock**) to “On”—ensures biometrics unlock your device.
  5. Optional: Enable **Other Apps**—Ledger Live uses system-level security, not app-specific biometrics.
* **Android**:
  1. Open **Settings** > **Security** (or **Biometrics and Security**—varies by manufacturer, e.g., Samsung, Google).
  2. Tap **Fingerprint** (or **Face Unlock** if available):
     * Fingerprint: Register your finger—place it on the sensor multiple times.
     * Face Unlock: Scan your face (less secure—some devices warn it’s bypassable).
  3. Set a backup PIN/password—required for biometric setup.
  4. Ensure **Lock Screen** uses biometrics—go to **Lock Screen > Screen Lock Type**, select “Fingerprint” or “Face”.

**Step 2: Install and Set Up Ledger Live Mobile**

1. **Download the App**:
   * **iOS**: App Store > search “Ledger Live” (developer: Ledger) > **Get**.
   * **Android**: Google Play Store > search “Ledger Live” > **Install**.
2. **Launch Ledger Live**:
   * Open the app, tap **Get Started**.
   * Grant permissions:
     * Bluetooth (for Nano X pairing).
     * Notifications (optional, for price alerts).
3. **Pair Your Ledger**:
   * **Nano X (Bluetooth)**:
     * Enable Bluetooth on your phone and Nano X (blue icon on dashboard).
     * **Add a Ledger Nano X > Bluetooth**, select your device, match pairing code, approve on Nano X.
   * **Nano S Plus/Flex/Stax (USB)**:
     * Use a USB adapter (Lightning for iOS, USB-C OTG for Android), connect, select **USB**.
   * Status: “Ledger \[Model] – Ready”.

**Step 3: Secure Access with Biometrics**

* **Lock Your Device**:
  * Ensure your phone locks automatically (**Settings > Display & Brightness > Auto-Lock** on iOS; **Settings > Display > Screen Timeout** on Android)—set to 30 seconds or 1 minute.
  * Ledger Live opens only after unlocking—e.g., swipe up with Face ID (iOS) or tap fingerprint sensor (Android).
* **No App-Specific Biometrics**:
  * Ledger Live doesn’t prompt for Face ID/fingerprint within the app (unlike desktop’s optional password). If your device is unlocked, the app opens directly—biometric security is at the OS level.

**Step 4: Use Ledger Live Securely**

1. **Open the App**:
   * Lock your phone, then unlock with Face ID/fingerprint—tap Ledger Live to access.
   * Example: iPhone with Face ID—look at the screen, swipe up, app opens.
2. **Manage Assets**:
   * Check balances (**Portfolio**), send/receive funds, stake—biometrics secure initial access, Ledger signs transactions.
3. **Test Security**:
   * Lock your phone—without unlocking, Ledger Live won’t open (shows lock screen).

**Security Best Practices**

* **Device Lock**: Enable biometrics and a strong PIN/password—Ledger Live relies on this (see “Managing Recovery Phrases” for broader security).
* **Never Share Seed**: Your 24-word recovery phrase stays on your Ledger—don’t enter it in the app (see “Why Never Share Your Seed”).
* **Verify App**: Download only from **App Store** (iOS) or **Google Play Store** (Android)—avoid phishing (see “Avoiding Phishing Scams”).
* **Transaction Signing**: Confirm sends on your Ledger’s screen—biometrics don’t bypass this (see “Verifying Transactions”).
* **Update**: Keep Ledger Live and OS current—check **App Store/Play Store** for app updates, firmware via desktop (**My Ledger > Firmware**).

**Limitations**

* **No App-Level Biometrics**: Unlike some wallets (e.g., Trust Wallet), Ledger Live doesn’t require Face ID/fingerprint to open after device unlock—security depends on your phone’s lock screen.
* **OS Dependency**: If biometrics fail (e.g., wet finger, mask on), use your PIN—Ledger Live follows OS behavior.
* **Nano X Only**: Bluetooth enhances mobile convenience—other models need USB adapters, less seamless.

**Troubleshooting**

* **Biometrics Not Working**:
  * Re-register Face ID/fingerprint (**Settings > Face ID & Passcode** or **Security**)—test with another app.
  * Update OS—iOS 13+/Android 8+ required.
* **App Opens Without Biometrics**:
  * Check lock screen settings—ensure it’s active and biometrics are enforced.
  * Restart phone—re-lock to test.
* **Ledger Pairing Fails**: See “Setting Up Ledger Live on iOS/Android”—re-pair Bluetooth or test USB adapter.

**Conclusion**

Using biometric authentication with Ledger Live on mobile relies on your device’s Face ID (iOS) or fingerprint (Android) to secure access—set it up in your phone’s settings, install Ledger Live, and pair your Ledger. It’s not app-specific; once your device unlocks, Ledger Live opens, with transaction security handled by your Ledger. Takes 5 minutes to enable—enhances convenience without compromising your keys.