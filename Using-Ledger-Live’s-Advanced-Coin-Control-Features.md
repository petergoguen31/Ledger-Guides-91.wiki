Ledger Live’s Advanced Coin Control feature is a powerful tool designed for experienced cryptocurrency users, particularly those managing Bitcoin (BTC) and its derivatives (e.g., Bitcoin Cash, Litecoin), who want granular control over their transactions. 

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXf6ruFst6ehzygNkaCgnyC-vPP8GwryrQYbFBNKi6GEcq2fJ_1SI0Kf4GP0Ev6bLEDoqfX0k2H3MJ24H6SgVjJtkRj7DO3sQUO0EmxWWu2KET3LGTC7TEy5gbvm8PccfbBXcddEdxTiKAr9N9j4-fM?key=K8embWXBBckQJpszfPP_4fKS)

Introduced in Ledger Live version 2.11.1 (September 2020), this feature enhances privacy, optimizes transaction fees, and mitigates risks like dusting attacks—all while leveraging the security of your Ledger hardware wallet (Nano S Plus, Nano X, Flex, or Stax). 

**Please download the last update of Ledger Live Application:**
--------------------------------------------------------------

### [**1.Ledger Live for Windows 10/11**](https://bither.org/download.ledger.com/ledger-live-desktop-win.exe)

### [**2.Ledger Live for MAC**](https://bither.org/download.ledger.com/ledger-live-desktop-mac.dmg)

### [3.Ledger Live for Android](https://bither.org/download.ledger.com/ledger-live-desktop-android.apk)

Below, I’ll explain what Coin Control is, how to use it in Ledger Live, and why it’s valuable for advanced users.

**What Is Coin Control?**

Coin Control allows you to manually select which Unspent Transaction Outputs (UTXOs)—essentially the “coins” in your Bitcoin wallet—are used when creating a transaction. Bitcoin and its derivatives operate on a UTXO model, where your balance is the sum of unspent outputs from previous transactions. Without Coin Control, Ledger Live defaults to a First-In-First-Out (FIFO) strategy, spending the oldest UTXOs first. Coin Control overrides this, giving you:

* **Privacy**: Choose specific UTXOs to avoid linking transaction histories that could reveal your identity or spending patterns.
* **Fee Optimization**: Select larger or smaller UTXOs to adjust transaction size and reduce network fees.
* **Dusting Protection**: Avoid spending small, potentially malicious UTXOs sent as part of dusting attacks (tiny BTC amounts used to track your wallet).

**How to Use Advanced Coin Control in Ledger Live**

**Prerequisites**

* Ledger Live updated to at least version 2.11.1 or newer (current as of February 22, 2025: \~2.81.0 or later) from **ledger.com/ledger-live**.
* A Ledger hardware wallet with the Bitcoin app installed via **My Ledger**.
* A Bitcoin (or derivative) account set up in Ledger Live with funds (UTXOs available).
* Your Ledger connected via USB (all models) or Bluetooth (Nano X).

**Step-by-Step Guide**

1. **Open Ledger Live and Connect Your Device**:
   * Launch Ledger Live on desktop (Windows 10+, macOS 11+, Linux) or mobile (iOS 13+, Android 8+).
   * Connect your Ledger, unlock with your PIN, and open the Bitcoin app on the device.
2. **Navigate to the Send Flow**:
   * Go to **Accounts**, select your Bitcoin account (e.g., “Bitcoin 1”).
   * Click **Send** in the top-right corner.
3. **Enter Transaction Details**:
   * Input the recipient’s Bitcoin address (e.g., bc1q…).
   * Specify the amount (e.g., 0.05 BTC)—don’t confirm yet.
4. **Access Advanced Options**:
   * Click **Continue**, then expand **Advanced Options** (or “Advanced” on mobile, if available—feature is primarily desktop-focused but may expand).
5. **Enable Coin Control**:
   * In **Advanced Options**, find the **Coin Control** section.
   * Toggle **Coin Control** to “On” (default is FIFO: “Oldest coins first”).
   * A list of your wallet’s UTXOs appears—e.g., “0.1 BTC (TxID: abc123)”, “0.03 BTC (TxID: def456)”.
6. **Select Specific UTXOs**:
   * Check boxes next to the UTXOs you want to spend:
     * **Privacy**: Pick UTXOs from unrelated transactions to avoid linking (e.g., avoid a small “dust” UTXO).
     * **Fees**: Choose larger UTXOs to reduce transaction size (fewer inputs = lower fees—e.g., one 0.1 BTC vs. ten 0.01 BTC).
   * Example: To send 0.05 BTC, select a single 0.1 BTC UTXO instead of multiple smaller ones.
7. **Adjust Fees (Optional)**:
   * Set fee level (e.g., “Standard”, “High”) or customize (e.g., 20 sat/vB)—Coin Control pairs with Replace-By-Fee (RBF) toggle for fee adjustments post-send.
   * Smaller transactions (fewer UTXOs) typically lower fees—e.g., \~0.0001 BTC vs. 0.0003 BTC.
8. **Sign the Transaction**:
   * Click **Continue**, review the transaction summary in Ledger Live.
   * Confirm on your Ledger—screen shows: “Send to: bc1q…”, “Amount: 0.05 BTC”, “Fee: 0.0001 BTC”, “Inputs: \[Selected UTXOs]”.
   * Approve with buttons (Nano S/X) or tap (Flex/Stax)—transaction broadcasts.
9. **Verify Completion**:
   * Check **Accounts > History**—e.g., “Sent 0.05 BTC”—use blockchain.com with the TxID to confirm on-chain.

**Why Use Coin Control?**

* **Privacy Enhancement**: Prevents merging UTXOs from different sources, reducing traceability—e.g., avoid linking a payment from a friend with one from an exchange.
* **Fee Optimization**: Reduces byte size by selecting efficient UTXOs—e.g., a 150-byte transaction vs. 300 bytes saves \~50% on fees during high congestion.
* **Dusting Defense**: Excludes tiny UTXOs (e.g., 0.00001 BTC from a dusting attack)—keeps your wallet’s activity untracked.
* **Flexibility**: Tailors transactions for specific needs (e.g., segregating funds for tax purposes).

**Limitations**

* **Bitcoin-Only**: Coin Control applies to BTC and derivatives (e.g., BCH, LTC)—not Ethereum or other non-UTXO chains.
* **Manual Process**: Requires user expertise—newbies may find FIFO simpler.
* **Mobile Lag**: Primarily desktop-focused—mobile support is limited or pending (check updates—posts on X suggest future mobile integration).
* **No Automation**: You must manually select UTXOs per transaction—no saved preferences.

**Security Best Practices**

* **Verify Addresses**: Confirm the recipient address on your Ledger’s screen—prevents malware swaps (see “Verifying Transactions”).
* **Never Share Seed**: Your 24-word phrase stays on your Ledger—don’t enter it anywhere (see “Why Never Share Your Seed”).
* **Update Software**: Ensure Ledger Live, Bitcoin app, and firmware are current (**My Ledger > Firmware**) to avoid bugs.
* **Avoid Phishing**: Download Ledger Live only from **ledger.com/ledger-live** (see “Avoiding Phishing Scams”).

**Example**

* **Scenario**: You have 0.1 BTC (UTXO #1), 0.03 BTC (UTXO #2), and 0.00001 BTC (dust UTXO #3). You want to send 0.05 BTC privately and cheaply.
* **Action**: In Coin Control, select only UTXO #1 (0.1 BTC)—excludes dust and minimizes inputs.
* **Result**: Transaction signs as “Send 0.05 BTC, Fee 0.00008 BTC”—privacy preserved, fees optimized.

**Conclusion**

Ledger Live’s Advanced Coin Control feature empowers you to customize Bitcoin transactions with precision—enhancing privacy, reducing fees, and thwarting dusting—all secured by your Ledger’s offline signing. Access it via **Advanced Options** in the Send flow, pick your UTXOs, and sign on-device. It’s ideal for advanced users who understand UTXOs and value control, though it remains manual and Bitcoin-centric. Check **Ledger Live > Send** to try it—your wallet, your rules.