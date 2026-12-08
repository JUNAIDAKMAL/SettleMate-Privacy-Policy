# Privacy Policy for SettleMate

**Effective Date:** December 8, 2026  
**Last Updated:** December 8, 2026  
**Developer:** Junaid Akmal  
**Application:** SettleMate — Personal Debt & Credit Ledger (iOS)

---

## 1. Introduction
Welcome to **SettleMate** ("SettleMate", "we", "our", or "us"). SettleMate is designed from the ground up as a private, on-device personal debt and credit ledger. Your financial records and relationships belong exclusively to you.

**We do NOT:**
* Operate external servers to store or inspect your financial ledger.
* Sell, rent, lease, or monetize your personal information.
* Include third-party analytics, advertising SDKs, data brokers, or cross-app tracking frameworks (IDFA is not used).

---

## 2. Information Stored & Processed

All records and preferences you create in SettleMate are stored locally on your iOS device using Apple's **SwiftData** framework and standard iOS storage.

### A. Ledger & Payment Card Data You Provide
* **Contacts & Ledger Entries:** Contact names, optional phone numbers or emails, notes, transactions (lent or borrowed amounts, titles, categories, dates, and due dates), and partial repayments.
* **Personal Payment Card:** Your display name, bank/UPI/IBAN provider name, account identifier, and QR payload stored locally so you can generate and share payment cards or PDF statements when you choose.
* **App Preferences:** Your biometric lock toggle and selected display currency stored locally in `UserDefaults`.

### B. Device Permissions & Apple Frameworks
* **Face ID / Touch ID (`LocalAuthentication`):** Used solely on-device to lock and unlock the app. Biometric authentication is handled exclusively by Apple's Secure Enclave; biometric data is never accessible to SettleMate.
* **Contacts Access (`ContactsUI`):** Used only when you explicitly choose to import a contact via the system contact picker. Only the selected contact's name, phone number, and email are copied into your local ledger. Your contact book is never uploaded or shared.
* **Sign in with Apple (`AuthenticationServices`):** Optional sign-in used solely to retrieve your display name and email locally to pre-fill and personalize your personal payment card.

### C. On-Device Storage & iCloud Sync (Coming Soon)
* **Current Storage:** All financial records are currently stored privately on your device only.
* **Future iCloud Sync:** Private iCloud sync (CloudKit) across your devices is planned for an upcoming update. When introduced, synced records will live exclusively in your private Apple iCloud container, encrypted by Apple and inaccessible to us.

---

## 3. How Your Information Is Used
1. **Ledger & Visual Analytics:** Calculating balances, repayment progress, and charts entirely on your device.
2. **Statements & Sharing:** Generating PDF account statements and QR payment cards locally when you explicitly share or export them via the iOS Share Sheet.
3. **App Privacy Lock:** Securing your records when Face ID / Touch ID lock is enabled.

---

## 4. Third-Party Services
SettleMate does not embed third-party analytics or advertising services. Optional Apple system services (such as Sign in with Apple) are governed by [Apple's Privacy Policy](https://www.apple.com/legal/privacy/).

---

## 5. Data Security, Retention & Deletion
Your data is protected on-device by iOS hardware encryption and optional biometric lock.

* **Individual Deletion:** Delete any transaction, repayment, or contact at any time inside the app.
* **Full Ledger Reset:** Go to **Settings → Data Management → Erase All Data** to permanently delete all stored contacts, debts, repayments, and transactions from your device.
* **Account Sign-Out / App Removal:** Sign out of Apple ID in Settings to clear stored Apple Sign In name/email, or uninstall SettleMate to remove all local app data.

---

## 6. Changes to This Privacy Policy
We may update this Privacy Policy from time to time (for example, when private iCloud sync is introduced). Any updates will be posted to this page with an updated "Last Updated" date.

---

## 7. Contact Us
If you have any questions, concerns, or privacy requests regarding SettleMate, please contact:

* **Developer:** Junaid Akmal
* **Email:** jonaid.akmal1@gmail.com
* **Privacy Policy Repository:** [https://github.com/JUNAIDAKMAL/SettleMate-Privacy-Policy](https://github.com/JUNAIDAKMAL/SettleMate-Privacy-Policy)
