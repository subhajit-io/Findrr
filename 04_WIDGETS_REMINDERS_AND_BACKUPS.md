# 04 - Home Screen Widgets, Scheduled Reminders & Manual Local Backups

## 1. Android Home Screen Widgets (`widget/`)

Findrr ships three native Android Home Screen widgets synchronized automatically whenever balances, transactions, or daily budgets change (`AppWidgetRefreshHelper`):

1. **Daily Budget Widget (`DailyBudgetWidgetProvider`):**
   - Displays today's remaining daily spending limit and budget status directly on the home screen.
2. **Quick Log Widget (`QuickLogWidgetProvider` + `QuickLogPopupActivity`):**
   - Toggle between **Expense** and **Income** and tap quick-amount presets (`₹50`, `₹100`, `₹200`, `₹500`) or open `QuickLogPopupActivity` to record cash/spending without launching the full app.
3. **App Folder Widget (`AppFolderWidgetProvider` + `AppFolderConfigActivity`):**
   - A customizable home screen folder of UPI and shopping apps configured via `AppFolderRepository`. Tapping an app triggers Findrr's mindful pause flow.

---

## 2. Scheduled Local Reminders (`service/`)

All reminders run locally on the device via Android `AlarmManager` and are restored automatically after phone reboot (`BOOT_COMPLETED`):

- **6:00 PM & 10:00 PM Daily Cash Check-In (`CashReminderScheduler` & `CashNotificationReceiver`):**
  - Sends two daily reminders (*Evening 6 PM* and *Night 10 PM*) to catch pocket-cash expenses like tea, snacks, or autos.
  - Supports **Android `RemoteInput` inline reply** directly from the notification shade to log a cash expense without opening the app.
- **Fixed Monthly Bill Reminders (`FixedExpenseReminderScheduler` & `FixedExpenseReminderReceiver`):**
  - Checks upcoming fixed bill due dates and notifies the user on their configured reminder day.
  - Includes **Snooze 3 Days** (`ACTION_FIXED_EXPENSE_SNOOZE_3D`) and **Mark Paid** (`ACTION_FIXED_EXPENSE_MARK_PAID`) notification action buttons.

---

## 3. Manual Local Backups & Data Portability (`BackupRepository`)

Findrr explicitly avoids silent scheduled background cloud or auto-backups (`AutoBackupScheduler` was removed). Backups happen strictly when the user taps a button:

1. **Manual Local Restore Points (`TransactionsScreen` → `Create Backup` & `Restore Logs`):**
   - Tapping **Create Backup** triggers `BackupRepository.createNamedRestorePoint(context)` to snapshot encrypted local state into a rolling history (`RestorePointHistorySheet`), allowing 1-tap rollback to a prior restore point.
2. **Full JSON Export & Import (`SettingsScreen`):**
   - Export all encrypted local data into a portable JSON backup string/file (`BackupRepository.exportBackupJson`) or restore from a saved JSON backup (`BackupRepository.restoreBackupJson`).
3. **CSV Statement Export (`CsvExporter`) & Recycle Bin (`RecycleBinSheet`):**
   - Export transaction history as CSV for spreadsheets, and recover or permanently purge deleted transactions from the Recycle Bin.
4. **Clear Transaction History & Full Wipe (`SettingsScreen`):**
   - Users can clear all transaction history inside `SettingsScreen → Clear All Transactions`, or uninstall Findrr to wipe 100% of local preferences, balances, notes, and restore points permanently.
