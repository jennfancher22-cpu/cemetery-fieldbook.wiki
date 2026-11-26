# GraveHopper — Help & Troubleshooting

Quick help for synchronization, backups, GEDCOM updates, and starting over. New user? See [[Quick Start|Quick-Start]]. For visits and photographs, see [[Using GraveHopper|Using-GraveHopper]].

## 1. What does the sync status mean?

| Status | What to do |
| --- | --- |
| **Cloud disconnected** | GraveHopper still works on this device. If you want cloud syncing, use the connection control in the header. |
| **Sync OFF** | Automatic syncing is turned off. Use the header control if you want to turn it on. |
| **Sync ON** | Automatic syncing is enabled. Check the **Last checked** and **Last synced** times to understand recent activity. |
| **Sync RETRYING** | A temporary connection problem interrupted a check. Restore internet access; GraveHopper will attempt to retry. |
| **Sync PAUSED** | GraveHopper stopped to protect your changes. Open **Sync needs attention** and follow the message shown. |

> <img width="350" alt="sync-needs-attention" src="https://github.com/user-attachments/assets/333cd1f9-8efa-4a3c-8903-b5a50c6f2768" />

*Example of a paused synchronization from an earlier tested version. Your screen may show a different explanation and newer version number.*

**Important:** **Sync ON** means automatic checks are enabled; it does not guarantee that a change was just transferred. If a problem needs review, don't reset your database as the first troubleshooting step.

## 2. My devices aren't showing the same changes

1. Check that both devices show **Cloud connected** and **Sync ON**.
2. Check that they use the **same OneDrive account**.
3. Review the last-check times. A newly saved change may not appear immediately.
4. If a device shows **Sync RETRYING**, restore internet access and let it retry.
5. If it shows **Sync PAUSED**, open **Sync needs attention**. Follow any safe-recovery or conflict-review instructions shown there.

**Don't import the GEDCOM separately on the second device.** Join the existing cloud-connected GraveHopper using **I already use GraveHopper on another device**.

## 3. Save or restore a backup

1. Expand **Backups**.
2. Under **Local Backups**, use the download/export option to save a copy to your device.
3. To restore a saved copy, use the restore option and review the confirmation carefully. A restore changes the data on that device.
4. If connected to OneDrive, **Cloud Backups** provides additional backup and restore options.

> <img width="935" height="260" alt="data-tools" src="https://github.com/user-attachments/assets/6144b9a0-c161-4592-9c31-38035cd5f3ab" />

*Backups and Data Tools are separate sections near the bottom of GraveHopper.*

**Remember:** Backups are for recovery. **Sync ON** is for keeping devices in step; synchronization is not a substitute for keeping a separate backup of information you cannot easily recreate.

## 4. Check your data with the Integrity Audit

1. Open **Data Tools → Data Integrity Audit**.
2. Select a **GEDCOM** exported from your genealogy program.
3. Read the results. The audit is **read-only**; it does not modify records.
4. If findings require review, compare them with your genealogy program before making any changes.

> <img width="1000" height="500" alt="integrity-audit" src="https://github.com/user-attachments/assets/f0f7545a-d96a-43d5-ae69-94c711273d6b" />

*Example of an audit that found no inconsistencies. Your counts and findings will differ.*

Some GEDCOM burials do not identify a cemetery by name; missing cemetery names may be informational rather than errors.

## 5. My family tree changed. How do I update GraveHopper?

1. Export a **new GEDCOM** from your genealogy software.
2. Open **Data Tools → Update from Genealogy Database**.
3. Select **Compare a newer GEDCOM**.
4. Review the proposed changes. A comparison alone changes nothing.
5. Approve only the changes you want GraveHopper to apply.

GraveHopper is designed to protect your visit tracking, photographs, and notes while reviewing GEDCOM changes. It does **not** write updates back to Family Tree Maker or another genealogy program. See [[Using GraveHopper|Using-GraveHopper]] for the Change Log and PDF.

## 6. I want to start over

1. Open **Data Tools → Start Over**.
2. Read the warning and confirm only if you intend to clear **this device's local GraveHopper data**.
3. To establish a fresh multi-device database, disconnect old cloud syncing and handle the existing cloud data separately before importing a new GEDCOM.

**Start Over is destructive.** It does **not** automatically erase other devices or OneDrive cloud copies. If you only want to bring your family tree up to date, use **Update from Genealogy Database**, not Start Over.

## 7. Privacy and device support

- GraveHopper stores records on your device and, if you choose cloud connection, in your own **OneDrive** application folder.
- Cloud backup data is readable JSON and **not encrypted by GraveHopper**. Protect your OneDrive account.
- Tested so far: **Family Tree Maker GEDCOM**, **Chrome on Windows**, **Android**, and **OneDrive**.
- **iPhone/iPad, other browsers, GEDCOM exports from other programs, and other cloud providers have not yet been verified**.

---

*Screenshots are from real tested GraveHopper versions and contain no personal family-tree records. The page describes v7.23.9 behavior; interface labels may change in later releases.*
