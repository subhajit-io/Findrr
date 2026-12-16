# Findrr Public Architecture & Engineering Whitepaper
> **A 100% Free, 100% On-Device Personal Finance & Mindful Spending App for Android**  
> *Zero Accounts. Zero Tracking. Zero Cloud Servers. Engineered with Jetpack Compose, AndroidKeyStore AES-256-GCM, and PBKDF2-HMAC-SHA256.*

[![Platform](https://img.shields.io/badge/Platform-Android_10%2B_(API_29%2B)-3DDC84?style=for-the-badge&logo=android&logoColor=white)](#)
[![UI Framework](https://img.shields.io/badge/UI-Jetpack_Compose_Material_3-4285F4?style=for-the-badge&logo=jetpackcompose&logoColor=white)](#)
[![Architecture](https://img.shields.io/badge/Storage-On--Device_AndroidKeyStore_AES--256--GCM-00599C?style=for-the-badge&logo=security&logoColor=white)](#)
[![Notes Security](https://img.shields.io/badge/Notes-PBKDF2--HMAC--SHA256_%2B_AES--256--GCM-E53935?style=for-the-badge&logo=lock&logoColor=white)](#)
[![Privacy](https://img.shields.io/badge/Telemetry-Zero_Data_Collected_(AD__ID_Removed)-10B981?style=for-the-badge)](#)
[![Pricing](https://img.shields.io/badge/Pricing-100%25_Free_For_Individuals-2563EB?style=for-the-badge)](#)

---

## Executive Summary

Findrr (`com.solutionsdrawer.findrr`, v1.1.0) is a **100% free, 100% local on-device** personal finance and mindful spending Android application built by developer **[Subhajit Das](https://github.com/subhajit-io)** and security-audited by **[Sriman Kundu](https://github.com/sriman-git09)**.

It is designed around four strict guarantees:

1. **100% Local & Zero User Data Collected:** Findrr runs completely on your phone and **collects zero personal, financial, behavioral, or analytics data from the user**.
2. **Zero Accounts & Zero Cloud Dependency:** No sign-up, no email OTP, no passwords, no Supabase/Firebase backend, and no paywalls or credit systems. Every feature unlocks immediately on first launch.
3. **Zero Telemetry & Zero Ad Trackers:** Findrr contains zero analytics SDKs, zero ad networks (`com.google.android.gms.permission.AD_ID` is explicitly removed via `tools:node="remove"`), zero crash telemetry, and requests zero SMS, Call Log, Contacts, Location, Microphone, or Accessibility permissions.
4. **Hardware-Backed On-Device Encryption:** All financial records (transactions, main balance, digital wallets, cash wallet, daily budgets, fixed bills, monthly autopay, gift/shagun ledger, and local restore points) are encrypted locally on the device using **AndroidKeyStore AES-256-GCM**, while private Notes use a second independent layer of **4-digit PIN PBKDF2-HMAC-SHA256 (100,000 iterations) + AES-256-GCM** encryption and auto-lock/wipe from memory on background. Additional device leak protections include `FLAG_SECURE` (when App PIN Lock is enabled), `VISIBILITY_PRIVATE` redacted notifications, and sensitive-clipboard tagging on JSON exports.

---

## High-Level System Topology

```mermaid
flowchart TD
    subgraph Client ["Android Client Device (100% On-Device Findrr v1.1.0)"]
        UI["Jetpack Compose UI (Material 3)<br/>Home • History • Tools • Profile • Settings"]
        VM["FinanceViewModel & StateFlow"]

        subgraph Services ["On-Device Services & Scanners"]
            Mindful["MindfulSpendingHelper<br/>5-Second Pre-Payment Pause"]
            QR["UpiQrScannerSheet<br/>CameraX + ML Kit Barcode (Offline)"]
            Alarms["AlarmManager Schedulers<br/>6 PM & 10 PM Cash Check-Ins • Bill Alerts"]
            Widgets["3 Home Screen Widgets<br/>Daily Budget • Quick Log • App Folder"]
        end

        subgraph CryptoLayer ["On-Device Cryptography"]
            Keystore["SecureStorageHelper<br/>AndroidKeyStore AES-256-GCM"]
            NotesCrypto["CryptoEngine<br/>PBKDF2-HMAC-SHA256 (100k) + AES-256-GCM"]
            Biometric["BiometricSecurityManager & App PIN<br/>RateLimiter + SecurityGuard"]
        end

        subgraph LocalStore ["Encrypted Local Sandbox (allowBackup=false)"]
            Repos["Encrypted Repositories<br/>Transactions • Wallets • Cash • Budgets<br/>Fixed Bills • Autopay • Shagun • Coupons"]
            RestorePts["Manual Local Restore Points & Recycle Bin"]
            NotesRepo["LegacyVaultRepository<br/>PIN-Encrypted Private Notes"]
            Export["CsvExporter & Full JSON Export / Import"]
        end
    end

    subgraph UserTriggered ["User-Triggered External Intents Only"]
        UPIApps["Installed UPI & Shopping Apps<br/>(Standard Android Intents)"]
        Browser["InAppBrowserSheet / Partner Deal URL<br/>(Only when user taps a link)"]
    end

    UI <--> VM
    VM <--> Repos
    VM <--> NotesRepo
    Repos <--> Keystore
    NotesRepo <--> NotesCrypto
    UI --> Biometric
    UI --> QR
    QR -->|Parsed UPI URI| UPIApps
    UI --> Mindful -->|After 5s Pause| UPIApps
    Alarms -->|Local Notifications & Inline Reply| Repos
    Widgets <--> Repos
    UI -->|Manual 'Create Backup' Button| RestorePts
    UI -->|User Tap| Export
    UI -.->|User Tap Only| Browser
```

---

## What Findrr Actually Does (Complete Feature Inventory)

### 1. App Entry, Security & Local Profile
- **App Lock (`PinSecurityLockSheet` & `BiometricSecurityManager`):** Optional 4-digit App PIN and device Fingerprint/Biometric unlock with brute-force lockout protection (`SecurityGuard` + `RateLimiter`).
- **Local Profile (`ProfileScreen`, `EditProfileSheet`, `AvatarSelectionDialog`):** Name, district/state, and 18 bundled 3D avatars saved strictly on-device with no login or OTP.

### 2. Three Bottom Navigation Tabs + Floating `+` Button
1. **Home (`DashboardScreen`):**
   - Expandable 10-second beginner quick-guide banner.
   - Today's Expense Summary briefing.
   - Unified Total Money card combining **Main Balance**, **Digital Wallets**, and **Cash Wallet**.
   - **Daily Spending Budget** card with automatic daily rollover across the month + **Budget Awareness & 5s Mindful Pause** toggle.
   - **Quick Pay UPI Launcher Hub** (`UpiLauncherHubCard`) + offline **UPI QR Scanner** (`UpiQrScannerSheet` powered by CameraX + ML Kit Barcode) + pending payment return confirmation.
   - **Fixed Bills & Calculator** overview card (`FixedMonthlyExpensesOverviewCard`) with 1-tap Mark Paid.
   - **Monthly Bills & Autopay** overview card.
   - **Last 5 Recent Activity** entries.
2. **History (`TransactionsScreen`):**
   - **All Transactions** tab: real-time search, All / Income / Expense / Transfer filter, source filter (Main Balance / ATM & Pocket Cash / Digital Wallets), swipe-to-delete to **Recycle Bin**, and inline edit.
   - **Spending Charts** tab (`AnalyticsScreen`): Spending Pie Chart, Monthly Income vs. Expense bar chart, Category Breakdown, and **Smart Budget Fixer** (`SmartBudgetFixerCard`).
   - **Data Safety & Portability**: Manual **Create Backup** button (encrypted local restore points in `RestorePointHistorySheet`), **CSV Export** (`CsvExporter`), and **Recycle Bin** (`RecycleBinSheet`).
3. **Tools (`MoreHubScreen`):**
   - **Fixed Bills & Calculator (`FixedExpensesSheet` + `CalculatorScreen`):** Recurring monthly bills with due & reminder dates plus an **8-mode Financial Calculator** (Standard with quick GST/discount buttons, Monthly SIP with Step-Up, Loan/EMI, One-Time FD/MF, Retirement FIRE, Price Rise Inflation, Tax & GST CGST/SGST split, and Trade Risk).
   - **Deals & Coupons (`SavingsHubSheet`):** 9 bundled partner deals plus daily-rotating Cuelinks offers free to reveal using earned Discipline Points across Finance, Books & Learning, and Lifestyle & Wellness.
   - **Digital Wallets (`DigitalWalletSheet`):** Track Paytm, PhonePe, Amazon Pay, MobiKwik, and custom wallets.
   - **Notes (`LegacyVaultSheet`):** Simple 4-digit PIN-encrypted private notes stored locally via PBKDF2-HMAC-SHA256 + AES-256-GCM; automatically locks and wipes decrypted notes from memory when backgrounded.
   - **Gift & Shagun Tracker (`GiftingLedgerSheet`):** Given vs. Received gifts and cash envelopes ledger for weddings and festivals.
4. **Floating `+` Button (`AddTransactionDialog`):**
   - Log **Expense**, **Income**, or **Transfer** (between Main Balance, Digital Wallet, and Pocket Cash Wallet) with a built-in inline expression math calculator (`ExpenseMathEvaluator`) and custom date selection.

### 3. Settings, Reminders & Mindful Spending (`SettingsScreen` & `service/`)
- **5-Second Mindful Spending Pause (`MindfulSpendingHelper`, `MindfulAppsManagerScreen`):** Grouping of UPI & shopping apps controlled via a unified **5s Mindful Pause & Budget Alerts** switch in Settings — zero Accessibility Services, zero Usage Access, zero screen reading.
- **Daily Cash Check-In (`CashReminderScheduler` & `CashNotificationReceiver`):** Local 6:00 PM Evening & 10:00 PM Night notifications (`VISIBILITY_PRIVATE` with redacted lock-screen summary) with inline reply to log pocket cash in one tap.
- **Fixed Bill Reminders (`FixedExpenseReminderScheduler`):** Scheduled due-date alerts with 3-day snooze and 1-tap Mark Paid actions, restored across reboots (`BOOT_COMPLETED`).
- **Full JSON Backup Export/Import & Clear History (`SettingsScreen`):** Export (with Android sensitive-clipboard protection) or restore a full JSON backup anytime, clear transaction history, or uninstall to permanently erase all local encrypted app data.

### 4. Three Home Screen Widgets (`widget/`)
- **Daily Budget Widget (`DailyBudgetWidgetProvider`):** Remaining daily spending limit on the Android home screen.
- **Quick Log Widget (`QuickLogWidgetProvider` + `QuickLogPopupActivity`):** One-tap popup to log cash/expense/income without opening the full app.
- **App Folder Widget (`AppFolderWidgetProvider` + `AppFolderConfigActivity`):** Custom home screen folder for UPI & shopping apps routed through Findrr's mindful pause.

---

## Data Privacy & Cuelinks Affiliate Declaration

### 1. Local-Only Guarantee (Zero User Data Taken)
Findrr does not operate user databases, cloud sync servers, or telemetry pipelines. Your profile, balances, transactions, budgets, fixed bills, gifting records, and PIN-encrypted notes remain **100% local on your Android device** and are never collected or uploaded by Findrr.

### 2. Cuelinks Deals & Commission Disclosure (What Data Is Shared & How)
Findrr includes a **Deals & Coupons** tool (`SavingsHubSheet`) with 9 bundled merchant deals and daily-rotating Cuelinks offers that unlock **100% free on-device** with zero fees or credit purchases:
- **What data is taken and how:**
  1. Default bundled coupons work completely offline without contacting any server.
  2. Only when fetching public partner offers from the Cuelinks API (`https://www.cuelinks.com/api/v2/coupons.json`) or when you explicitly tap **"Visit Partner Deal"** to open a merchant link in your browser, **standard HTTPS network/browser metadata**—specifically your **IP address**, **device/browser User-Agent**, and the **Cuelinks campaign/click referral tag**—is processed by Cuelinks and the destination merchant website to load the offer and attribute the referral.
  3. **Zero Findrr Financial or Personal Data Shared:** Findrr **never** sends your name, email, phone number, balances, transaction history, budgets, or private notes to Cuelinks or any merchant.
- **Affiliate Commission Disclosure:** Partner deal URLs in Deals & Coupons use Cuelinks affiliate links. If you choose to tap a deal and complete a qualifying purchase on the merchant's site, **Findrr earns an affiliate commission** at zero extra cost to you.

---

## Creators & Credits

| Role | Name | GitHub Profile |
| :--- | :--- | :--- |
| **Developer** | **Subhajit Das** | [@subhajit-io](https://github.com/subhajit-io) |
| **Security Auditor** | **Sriman Kundu** | [@sriman-git09](https://github.com/sriman-git09) |

---

## Documentation Navigation Directory

| Document | Primary Audience | Key Topics Covered |
| :--- | :--- | :--- |
| [**01_SYSTEM_OVERVIEW.md**](01_SYSTEM_OVERVIEW.md) | Software Architects & Android Devs | MVVM + StateFlow architecture, package layout, Gradle/SDK stack, and manifest locks. |
| [**02_ZERO_KNOWLEDGE_SECURITY.md**](02_ZERO_KNOWLEDGE_SECURITY.md) | Security Researchers & Auditors | AndroidKeyStore AES-256-GCM, PBKDF2-HMAC-SHA256 Notes encryption, Biometric/PIN lock, and threat model. |
| [**03_MINDFUL_SPENDING_AND_TOOLS.md**](03_MINDFUL_SPENDING_AND_TOOLS.md) | Mobile Engineers & Product Designers | 5s Mindful Pause, offline UPI QR scanner, 8-mode calculator, Deals & Coupons (Cuelinks disclosure), Wallets, Notes, and Shagun. |
| [**04_WIDGETS_REMINDERS_AND_BACKUPS.md**](04_WIDGETS_REMINDERS_AND_BACKUPS.md) | Android System Engineers | 3 Home Screen Widgets, AlarmManager notifications, manual Restore Points, and JSON/CSV portability. |
| [**ARCHITECTURE_DIAGRAMS.md**](ARCHITECTURE_DIAGRAMS.md) | Visual Learners & Presenters | Mermaid flowcharts and sequence diagrams matching the current codebase. |

---

*Developer: [Subhajit Das](https://github.com/subhajit-io) • Security Auditor: [Sriman Kundu](https://github.com/sriman-git09)*  
*Applies to Findrr Android v1.1.0 (`com.solutionsdrawer.findrr`)*
