# 03 - Mindful Spending Hub, UPI QR Scanner & Financial Tools

## 1. Mindful Spending Launcher (`UpiLauncherHubCard` & `MindfulSpendingHelper`)

Instead of relying on intrusive Android `BIND_ACCESSIBILITY_SERVICE` or `PACKAGE_USAGE_STATS` background monitoring, Findrr provides an intentional **Quick Pay UPI & Shopping App Hub** directly on the Home dashboard (and via a customizable Home Screen App Folder widget):

- **40+ Curated Indian Apps (`MindfulAppModels`):** Covers major UPI/banking apps (Google Pay, PhonePe, Paytm, CRED, BHIM, Amazon Pay, YONO SBI, iMobile, PayZapp, Super.money, Navi, Slice, Jupiter, Fi, Freecharge, MobiKwik, Kotak 811, Axis Mobile, PNB ONE, etc.) and e-commerce apps (Amazon, Flipkart, Myntra, Meesho, Nykaa, Ajio, Tata CLiQ, Blinkit-compatible flows, JioMart, etc.).
- **5-Second Mindful Pause:** When Budget Awareness is enabled, tapping an app fires a calm 5-second reflection pause (`MindfulPauseDialog` / notification prompt) asking *"Do you really need this right now?"* before launching the target package via standard Android `Intent`.
- **Zero Screen Scraping:** Findrr never inspects another app's UI, payment amount, merchant screen, or notifications.

---

## 2. Offline On-Device UPI QR Scanner (`UpiQrScannerSheet`)

- **Pipeline:** Uses **CameraX** preview bound to **Google ML Kit Barcode Scanning** strictly on-device when the user taps **Scan QR**.
- **Privacy Guarantee:** Camera permission (`CAMERA`) is optional and active only while the scanner sheet is open. Zero images or videos are saved or uploaded.
- **Flow:**
  1. Scans standard `upi://pay?pa=...&pn=...&am=...` QR payloads locally.
  2. Lets the user review/adjust the amount and pick their installed UPI app.
  3. Launches the UPI payment app via standard Android `ACTION_VIEW` intent and records a pending confirmation (`PendingPaymentRepository` + `PendingPaymentReturnSheet`) so the user can confirm saving the transaction in one tap upon returning.

---

## 3. Daily Budget Auto-Rollover & Awareness (`BudgetRepository`)

- Users can set either a **Daily Target** or a **Monthly Spending Budget**.
- **Dynamic Rollover:** When configured as a monthly budget, underspending today automatically increases the remaining daily allowance across future days of the month; overspending adjusts remaining days transparently.
- **Smart Budget Fixer (`SmartBudgetFixerCard`):** Inside **History → Spending Charts**, users see actionable category-level budget adjustment suggestions based on real local spending.

---

## 4. Tools Hub (`MoreHubScreen`)

The **Tools** tab (`MoreHubScreen.kt`) organizes five dedicated offline utilities:

1. **Fixed Bills & Calculator (`FixedExpensesSheet` + `CalculatorScreen`):**
   - Manage recurring monthly fixed bills (rent, utilities, EMIs, tuition) with custom due days, reminder days, 1-tap Mark Paid (which also logs the transaction), and swipe/edit controls.
   - **8-Mode Financial Calculator:**
     - *Standard:* Everyday calculator + 1-tap `+18% GST`, `-18% GST`, and quick discount helpers.
     - *Monthly SIP:* Compound growth with optional annual Step-Up %.
     - *Loan / EMI:* Monthly EMI, total interest, and total repayment.
     - *One-Time (FD/MF):* Lump-sum compounding calculator.
     - *Retirement Goal (FIRE):* 25× annual expense corpus projection with inflation.
     - *Price Rise (Inflation):* Future cost and purchasing power impact.
     - *Tax & GST:* Forward/reverse GST calculator with CGST (50%) + SGST (50%) split.
     - *Trade Risk:* Stop-loss, target profit, and position sizing calculator.
2. **Deals & Coupons (`SavingsHubSheet` + `SavingsHubRepository` + `CouponApiService`):**
   - 9 bundled partner coupons plus daily-rotating Cuelinks deals across **Finance**, **Books & Learning**, and **Lifestyle & Wellness**, all unlocked **100% free on-device** with zero credit fees.
   - **Cuelinks Data & Commission Declaration:** Default deals are stored locally offline. Only when refreshing public partner deals via Cuelinks (`cuelinks.com/api/v2/coupons.json`) or when the user taps **Visit Partner Deal** to open an outbound affiliate link in their browser, standard HTTPS request metadata (IP address, User-Agent, and Cuelinks campaign/click referral ID) is processed by Cuelinks and the destination merchant. Findrr never shares any personal profile, balance, transaction, budget, or note data. When a user completes a qualifying purchase via a partner link, **Findrr earns an affiliate commission** at zero extra cost to the user.
3. **Digital Wallets (`DigitalWalletSheet` + `DigitalWalletRepository`):**
   - Dedicated balance and transfer tracking for Paytm, PhonePe, Amazon Pay, MobiKwik, and custom digital wallets separate from Main Balance and physical cash.
4. **Notes (`LegacyVaultSheet` + `LegacyVaultRepository`):**
   - Simple 4-digit PIN-encrypted private notes stored on-device with PBKDF2-HMAC-SHA256 + AES-256-GCM (`autoCorrectEnabled = false` on private note fields).
5. **Gift & Shagun Tracker (`GiftingLedgerSheet` + `GiftingLedgerRepository`):**
   - Log cash and physical gifts **Given** or **Received** at weddings, birthdays, and festivals, with net balance summaries.
