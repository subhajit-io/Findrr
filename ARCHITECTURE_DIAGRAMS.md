# Findrr Architecture Diagrams Catalog

Visual reference of the active data flows, cryptographic boundaries, and component lifecycles in **Findrr v1.1.0 (100% Free, 100% On-Device)**.

---

## 1. End-to-End Local-First System Topology

```mermaid
flowchart TB
    subgraph Device ["Android Device Sandbox (allowBackup=false)"]
        subgraph UI ["Jetpack Compose M3 + Widgets"]
            Dash["DashboardScreen (Home)"]
            Hist["TransactionsScreen & AnalyticsScreen (History)"]
            Tools["MoreHubScreen (Tools)"]
            Prof["ProfileScreen & SettingsScreen"]
            Widgets["DailyBudget • QuickLog • AppFolder Widgets"]
        end

        VM["FinanceViewModel (StateFlow + Coroutines)"]

        subgraph Crypto ["On-Device Cryptography"]
            KS["SecureStorageHelper<br/>(AndroidKeyStore AES-256-GCM)"]
            CE["CryptoEngine<br/>(PBKDF2-HMAC-SHA256 100k + AES-256-GCM)"]
            Lock["PinSecurityLockSheet & BiometricSecurityManager"]
        end

        subgraph Data ["Encrypted Local Repositories"]
            CoreRepos["Transactions • Banks • Wallets • Cash<br/>Budgets • Fixed Bills • Subscriptions • Shagun • Coupons"]
            NotesRepo["LegacyVaultRepository (PIN-Encrypted Notes)"]
            BackupRepo["BackupRepository (Manual Restore Points & JSON)"]
        end

        subgraph Edge ["On-Device Scanners & Alarms"]
            QR["CameraX + ML Kit UPI QR Scanner"]
            Mindful["MindfulSpendingHelper (5s Pause)"]
            Alarms["CashReminderScheduler (6 PM / 10 PM)<br/>FixedExpenseReminderScheduler"]
        end
    end

    UI <--> VM
    Widgets <--> CoreRepos
    VM <--> CoreRepos
    VM <--> NotesRepo
    VM <--> BackupRepo
    CoreRepos <--> KS
    BackupRepo <--> KS
    NotesRepo <--> CE
    UI --> Lock
    Dash --> QR
    Dash --> Mindful
    Alarms --> CoreRepos
```

---

## 2. PIN-Encrypted Private Notes Lifecycle (`LegacyVaultSheet`)

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant Sheet as LegacyVaultSheet (Compose UI)
    participant Lifecycle as LifecycleEventObserver
    participant VM as FinanceViewModel
    participant Repo as LegacyVaultRepository
    participant Crypto as CryptoEngine (PBKDF2 + AES-GCM)

    User->>Sheet: Open Tools → Notes & Enter 4-Digit PIN
    Sheet->>VM: unlockNotes(pin)
    VM->>Repo: getDecryptedNotes(context, pin)
    Repo->>Crypto: deriveKey(pin, perInstallSalt, 100k iterations)
    Repo->>Crypto: decrypt(ciphertext, AES/GCM/NoPadding)
    alt Valid PIN
        Crypto-->>Repo: Plaintext SecureNote list
        Repo-->>VM: Populate in-memory StateFlow
        VM-->>Sheet: Render Notes List
    else Wrong PIN (AEADBadTagException)
        Crypto-->>Repo: Decryption Mismatch
        Repo-->>Sheet: Show Wrong PIN / Reset Locked Notes Option
    end

    Note over Sheet, Lifecycle: App moves to background (ON_STOP) or sheet closes
    Lifecycle->>VM: lockNotes()
    VM->>VM: Clear in-memory StateFlow & zero PIN state
```

---

## 3. Mindful Spending Pause & Offline UPI QR Flow

```mermaid
flowchart TD
    A["User Taps UPI/Shopping App or 'Scan QR' on Home"] --> B{"Action Type?"}
    B -- "Scan QR" --> C["UpiQrScannerSheet (CameraX + ML Kit Offline)"]
    C --> D["Parse upi://pay URI Locally"]
    D --> E["Launch Chosen UPI App via Standard Intent"]
    E --> F["PendingPaymentReturnSheet: 1-Tap Confirm Save"]

    B -- "Tap Quick Pay App" --> G{"Budget Awareness ON?"}
    G -- "No" --> H["Launch App Immediately via Intent"]
    G -- "Yes" --> I["Show 5-Second Mindful Reflection Pause"]
    I --> J{"User Decision"}
    J -- "Skip & Save" --> K["Close Prompt • Money Saved"]
    J -- "Proceed after 5s" --> H
```

---

## 4. Manual Local Backup & Restore Flow (`BackupRepository`)

```mermaid
flowchart LR
    User["User Taps 'Create Backup' in History"] --> Export["BackupRepository.exportBackupJson()"]
    Export --> Snapshot["Encrypt & Store Named Restore Point Locally"]
    Snapshot --> List["Viewable in RestorePointHistorySheet"]
    List -->|1-Tap Restore| Restore["BackupRepository.restoreBackupJson()"]
    Restore --> Keystore["Re-encrypt into AndroidKeyStore Repositories"]
```
