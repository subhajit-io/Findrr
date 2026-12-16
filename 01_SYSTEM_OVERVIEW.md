# 01 - System Overview & Architecture Layers

## 1. Architectural Philosophy

Findrr v1.1.0 follows a **Local-First MVVM + Unidirectional Data Flow (UDF)** architecture written in Kotlin and Jetpack Compose. The entire application runs autonomously on the user's Android device with zero login screens, zero cloud backends, and zero background data collection.

```
┌────────────────────────────────────────────────────────┐
│                   PRESENTATION LAYER                   │
│   Jetpack Compose (Material 3) • Screens • Dialogs     │
│   3 Home Screen AppWidgets (RemoteViews + Popups)      │
└───────────────────────────┬────────────────────────────┘
                            │ User Intents & Actions
                            ▼
┌────────────────────────────────────────────────────────┐
│                      UI STATE LAYER                    │
│   FinanceViewModel • AuthViewModel (Local Profile)     │
│   StateFlow • Coroutines (Dispatchers.IO / Main)       │
└───────────────────────────┬────────────────────────────┘
                            │ Domain & Repository Calls
                            ▼
┌────────────────────────────────────────────────────────┐
│                  DOMAIN & SERVICE LAYER                │
│   MindfulSpendingHelper • CashReminderScheduler        │
│   FixedExpenseReminderScheduler • ExpenseMathEvaluator │
│   ComplianceValidator • BiometricSecurityManager       │
└───────────────────────────┬────────────────────────────┘
                            │ Encrypted Read / Write
                            ▼
┌────────────────────────────────────────────────────────┐
│                 ON-DEVICE DATA & CRYPTO LAYER          │
│   SecureStorageHelper (AndroidKeyStore AES-256-GCM)    │
│   CryptoEngine (PBKDF2-HMAC-SHA256 + AES-256-GCM)      │
│   Repositories (Transactions, Banks, Wallets, Cash,    │
│   Budgets, Fixed Bills, Subscriptions, Notes, Shagun)  │
└────────────────────────────────────────────────────────┘
```

---

## 2. Package Structure (`com.example.myfinance`)

| Package | Responsibility | Key Files |
| :--- | :--- | :--- |
| Root | App entry, navigation shell, Mindful Pause dialog | `MainActivity.kt` |
| `data/` | Reactive repositories, models, ViewModels, manual backup | `FinanceViewModel.kt`, `TransactionRepository.kt`, `BankAccountRepository.kt`, `DigitalWalletRepository.kt`, `CashWalletRepository.kt`, `BudgetRepository.kt`, `FixedExpenseRepository.kt`, `SubscriptionRepository.kt`, `LegacyVaultRepository.kt`, `GiftingLedgerRepository.kt`, `SavingsHubRepository.kt`, `BackupRepository.kt` |
| `service/` | AlarmManager notifications, inline cash reply, mindful pause | `CashReminderScheduler.kt`, `CashNotificationReceiver.kt`, `FixedExpenseReminderScheduler.kt`, `MindfulSpendingHelper.kt`, `BudgetAwarenessNotifier.kt` |
| `ui/` | Compose Material 3 screens & modal bottom sheets | `DashboardScreen.kt`, `TransactionsScreen.kt`, `AnalyticsScreen.kt`, `MoreHubScreen.kt`, `CalculatorScreen.kt`, `FixedExpensesSheet.kt`, `SavingsHubSheet.kt`, `DigitalWalletSheet.kt`, `LegacyVaultSheet.kt`, `GiftingLedgerSheet.kt`, `UpiQrScannerSheet.kt`, `ProfileScreen.kt`, `SettingsScreen.kt`, `PinSecurityLockSheet.kt` |
| `util/` | Cryptography, app lock, security checks, CSV export | `SecureStorageHelper.kt`, `CryptoEngine.kt`, `SecurityPreferences.kt`, `BiometricSecurityManager.kt`, `SecurityGuard.kt`, `RateLimiter.kt`, `ComplianceValidator.kt`, `CsvExporter.kt`, `ExpenseMathEvaluator.kt` |
| `widget/` | Android Home Screen AppWidgets & popup activities | `DailyBudgetWidgetProvider.kt`, `QuickLogWidgetProvider.kt`, `QuickLogPopupActivity.kt`, `AppFolderWidgetProvider.kt`, `AppFolderConfigActivity.kt`, `AppFolderRepository.kt` |

---

## 3. Technology Stack

| Layer / Component | Technology Selected | Architectural Rationale |
| :--- | :--- | :--- |
| **Application ID & Version** | `com.solutionsdrawer.findrr` (`1.1.0`) | Standalone open-architecture consumer release for individuals. |
| **Language** | Kotlin + Coroutines + StateFlow | Null-safe reactive state updates across UI screens and home screen widgets. |
| **UI Toolkit** | Jetpack Compose + Material 3 | Pure declarative UI with light/dark/system themes and zero legacy XML screen layouts (only AppWidget RemoteViews XML). |
| **Local Storage Encryption** | `SecureStorageHelper` (`AndroidKeyStore` AES-256-GCM) | Hardware-backed encryption key stored inside Android Keystore, isolating local JSON/preference payloads on device. |
| **Private Notes Encryption** | `CryptoEngine` (PBKDF2-HMAC-SHA256 + AES-256-GCM) | Independent 4-digit user PIN key derivation (100,000 iterations) so private notes cannot be decrypted without the PIN. |
| **UPI QR Scanning** | CameraX + Google ML Kit Barcode Scanning | Offline on-device QR parsing (`upi://pay?...`) with zero camera photo/video capture or upload. |
| **Biometric Authentication** | `androidx.biometric:biometric` | Native fingerprint/biometric prompt integrated into `PinSecurityLockSheet`. |
| **Scheduling & Widgets** | `AlarmManager` + `AppWidgetProvider` | Zero battery-draining foreground services; exact/inexact local alarms restored on `BOOT_COMPLETED`. |

---

## 4. Android Manifest Security Hardening

`AndroidManifest.xml` enforces strict least-privilege rules verified automatically at build time by the Gradle task `verifyReleaseManifestSecurity`:

- `android:allowBackup="false"`: Prevents Android OS/Google Drive cloud auto-backup from copying local app data off the device.
- `android:usesCleartextTraffic="false"`: Blocks unencrypted HTTP traffic across the application.
- `com.google.android.gms.permission.AD_ID` with `tools:node="remove"`: Guarantees zero Advertising ID access.
- **No Sensitive Background Permissions:** Explicitly excludes `READ_SMS`, `RECEIVE_SMS`, `READ_CALL_LOG`, `PROCESS_OUTGOING_CALLS`, `READ_CONTACTS`, `RECORD_AUDIO`, `BIND_ACCESSIBILITY_SERVICE`, `PACKAGE_USAGE_STATS`, and location permissions.
- **Network Scope (`INTERNET`):** Used strictly when the user explicitly opens a partner deal link, views external policy/GitHub pages inside `InAppBrowserSheet`, or refreshes optional deal feeds. Core finance workflows operate 100% offline.
