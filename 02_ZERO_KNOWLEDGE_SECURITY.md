# 02 - On-Device Cryptography & Security Architecture

## 1. Security Model: 100% Local-Only Privacy

Findrr does not operate user accounts, cloud vaults, authentication servers, or analytics pipelines. Because financial records never leave the user's phone unless the user manually exports a JSON or CSV file, there is **zero remote server attack surface** for transaction history, balances, or personal notes.

Findrr protects on-device data through two independent cryptographic layers plus app-level access controls:

1. **Layer 1 — Hardware-Backed Sandbox Storage (`SecureStorageHelper`)**: Protects all core financial repositories using `AndroidKeyStore` AES-256-GCM.
2. **Layer 2 — User-PIN Derived Encryption (`CryptoEngine`)**: Protects private Notes (`LegacyVaultRepository`) using a separate 4-digit PIN key derived via PBKDF2-HMAC-SHA256 (100,000 iterations) and AES-256-GCM.
3. **Layer 3 — App Lock & Brute-Force Protection (`SecurityPreferences`, `BiometricSecurityManager`, `SecurityGuard`, `RateLimiter`)**: Gates entry behind an optional 4-digit App PIN or device biometrics with cooldown lockouts.

---

## 2. Layer 1: AndroidKeyStore AES-256-GCM (`SecureStorageHelper`)

All repositories persist serialized JSON payloads through `SecureStorageHelper`:

- **Key Generation & Storage:** Generates a 256-bit AES key (`findrr_local_master_key_v1`) inside Android's hardware-backed `AndroidKeyStore` (`PURPOSE_ENCRYPT or PURPOSE_DECRYPT`, `BLOCK_MODE_GCM`, `ENCRYPTION_PADDING_NONE`).
- **Authenticated Encryption:** Every write generates a fresh cipher IV and 128-bit GCM authentication tag, stored in the format `ENC_V1:<ivBase64>:<ciphertextBase64>`.
- **Transparent Migration:** Any legacy unencrypted preference entry is automatically encrypted in-place on first read.
- **Backup Isolation:** `android:allowBackup="false"` in `AndroidManifest.xml` prevents Android OS auto-backup from extracting encrypted preference files or device-bound data.

---

## 3. Layer 2: PIN-Encrypted Private Notes (`CryptoEngine` + `LegacyVaultSheet`)

Private notes in **Tools → Notes** use a separate user-PIN cryptographic pipeline (`CryptoEngine.kt`) independent of the AndroidKeyStore master key:

```
User 4-Digit PIN + Per-Install Random Salt (SecureStorageHelper)
        │
        ▼  PBKDF2WithHmacSHA256 (100,000 iterations, 256-bit key)
  [Transient SecretKeySpec in RAM]
        │
        ├── Encrypt Note ──► Fresh 96-bit SecureRandom IV + AES/GCM/NoPadding (128-bit tag)
        │                    Stored as: <ivBase64>:<ciphertextBase64>
        │
        └── Lifecycle Auto-Lock (ON_STOP / Sheet Dispose)
                             ──► Decrypted StateFlow list wiped immediately from memory
```

### Key Properties of `LegacyVaultRepository` & `LegacyVaultSheet`
- **No Nominees / No Plaintext Storage:** Notes are purely private, on-device encrypted records with title, category tag, body text, and last-updated timestamp.
- **Wrong-PIN Detection:** Decryption uses GCM authentication tags (`AEADBadTagException` on mismatch), preventing tampered or wrong-PIN decryption.
- **Automatic Memory Wipe:** A `LifecycleEventObserver` listening for `Lifecycle.Event.ON_STOP` and a `DisposableEffect` on sheet dismissal clear entered PIN strings, close note editors, and invoke `viewModel.lockNotes()` to wipe decrypted note objects from in-memory `StateFlow`.
- **Safe Recovery Option:** If a user forgets their Notes PIN, they can explicitly confirm resetting locked notes so inaccessible ciphertext can be cleared without corrupting the rest of the app.

---

## 4. Layer 3: App Entry Lock, Biometrics & Brute-Force Guard

- **App Entry Lock (`PinSecurityLockSheet`):** Users can configure a 4-digit App Lock PIN and automatically unlock via device Fingerprint/Biometrics (`BiometricSecurityManager`) whenever device biometrics are enrolled.
- **Screen Capture & Lock-Screen Protection:** `MainActivity` enables `FLAG_SECURE` when App PIN Lock is active, blocking screenshots and recents thumbnails; local financial notifications use `VISIBILITY_PRIVATE` with redacted lock-screen summaries (`setPublicVersion`); and JSON clipboard exports are flagged with `ClipDescription.EXTRA_IS_SENSITIVE`.
- **PBKDF2 PIN Verification & Lockout (`SecurityPreferences`, `SecurityGuard`, `RateLimiter`):** App PINs are salted and hashed (never stored in plaintext). Repeated wrong PIN attempts trigger progressive cooldown lockouts (`getPinLockoutRemainingSeconds`).
- **Crash & Intent Safety:** `GlobalCrashShield` prevents uncaught exceptions from leaking raw stack traces into UI crashes, while `InternalIntentGuard` validates internal navigation and widget intents.

---

## 5. Build-Time & Runtime Privacy Verification

1. **`verifyReleaseManifestSecurity` (Gradle Task):** Inspects the merged release `AndroidManifest.xml` during builds and fails the release build if forbidden permissions (`READ_SMS`, `RECEIVE_SMS`, `READ_CALL_LOG`, `BIND_ACCESSIBILITY_SERVICE`, `AD_ID`, etc.) or `allowBackup="true"` appear.
2. **`ComplianceValidator`:** Documents the 100% local zero-user-data guarantee, clarifies Cuelinks outbound HTTPS metadata scope and affiliate commission disclosure, lists creators (**Subhajit Das** `https://github.com/subhajit-io` as Developer and **Sriman Kundu** `https://github.com/sriman-git09` as Security Auditor), and pairs with `SettingsScreen` controls for clearing transaction history and exporting/importing encrypted local data.

---

## 6. Security Credits

- **Developer:** Subhajit Das ([github.com/subhajit-io](https://github.com/subhajit-io))
- **Security Auditor:** Sriman Kundu ([github.com/sriman-git09](https://github.com/sriman-git09))
