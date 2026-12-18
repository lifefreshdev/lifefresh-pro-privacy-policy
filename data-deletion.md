# Data Deletion — LifeFresh QuickNote Pro

**Developer:** LifeFresh Pro  
**Applicable release:** 1.0.1 (version code 4)  
**Last updated:** December 18, 2026  
**Support:** [lifefresh101@gmail.com](mailto:lifefresh101@gmail.com)

This page explains how to delete particular CRM records or data while keeping your account, and the difference between local, cloud and full account deletion.

**Want to delete your entire account?** See [Account Deletion](account-deletion.md) or [email an account deletion request](mailto:lifefresh101@gmail.com?subject=Account%20deletion%20request%20%E2%80%94%20LifeFresh%20QuickNote%20Pro).

## 1. Choose the right action

| Action | What it removes | What it does not remove |
| --- | --- | --- |
| Delete a lead | Local lead and its linked local call history; applicable cloud deletion is queued | Other leads, account, existing exports |
| Delete Local Data | Active workspace's local leads, manual call logs and prior AI conversations | Firebase account, cloud records, all sync metadata, credentials, device settings or exports |
| Delete Cloud Backup | Eligible non-draft cloud lead records, including applicable deletion markers in that collection | Local CRM records, legacy cloud drafts or Firebase Authentication account |
| Delete Account | Registered account and targeted account-scoped cloud/local data on successful completion | Independent exported copies, other-device caches and data outside app control |
| Clear Android app storage/uninstall | App-private local contents on this installation | Firebase account and existing server data |

Archive is not deletion: archived records remain stored until removed.

## 2. Delete an individual lead

1. Open the Leads screen or the lead's profile.
2. Select the **Delete** action and confirm.
3. The app removes the local lead and linked local call-history rows for the active owner. Applicable reminders are canceled.

For an eligible registered non-draft lead, a deletion operation can be recorded for cloud sync even when automatic sync is off. If automatic sync is on, the app schedules the applicable synchronization work. Cloud deletion is not confirmed until the queued operation successfully reaches Firestore, through a later sync or backup as applicable. A limited deletion marker can remain in Firestore instead of the original CRM content to prevent accidental restoration. Other devices learn about deletion through their applicable synchronization or restore behavior.

A local-only draft is not uploaded as a normal cloud lead. Removing such a draft removes the local record; legacy drafts already in cloud storage follow the separate rules below.

Deleting a lead does not remove the information from files already exported, messages or copies held elsewhere.

## 3. Delete notes, reminders and call history

- Edit a lead to clear or change its notes. Clear, complete, dismiss or change its reminder using the available reminder controls. Completing or dismissing a reminder is not necessarily deletion of its underlying record or note.
- Full manual call history is stored locally; the last-call summary can be part of synchronized lead data. Deleting a lead removes its associated local call-history rows. Delete Local Data removes call logs belonging to the active owner. Full account deletion removes the current account's local call logs.
- This release does not provide a separate verified control for deleting an individual call-history entry. Contact support if you need assistance with one entry.
- A prior cloud or exported copy may still contain older information until the applicable update/delete is successfully processed or the copy is removed separately.

## 4. Delete local CRM data

1. Go to **Settings → Cloud Backup**.
2. Scroll to **Local Backup & Files** and its Danger Zone.
3. Select **Delete Local Data** and confirm.

The app checks for pending sync outbox entries, unresolved conflicts and pending synchronization metadata. If these exist, the reset may be blocked to prevent data loss or accidental reappearance. Resolve pending operations or contact support if you cannot safely proceed.

When local reset succeeds, it removes the active owner's local leads (including drafts and archived records), manual call logs and local AI chat sessions/messages, and cancels applicable reminders.

It does not delete the Firebase sign-in account, remove cloud CRM records, erase all sync metadata or credentials, remove other workspaces, clear all custom settings/audio, or erase exported files. The Firestore SDK may retain its own local cache. Cloud Restore or later applicable synchronization can restore data that remains in the cloud.

Guest mode uses the same local reset where available. It does not remove the guest's anonymous Firebase Authentication identity. For that request, see [Account Deletion](account-deletion.md).

## 5. Delete cloud CRM backup data

1. Sign in with a registered (non-anonymous) account.
2. Open **Settings → Cloud Backup**.
3. Select **Delete Cloud Backup**.
4. Confirm the warning and wait for the operation's result.

This process checks the account, reads cloud lead records and removes eligible non-draft lead documents in batches. Legacy cloud drafts are intentionally preserved for owner review in this narrower deletion flow. On successful completion, applicable local sync outbox/conflict/checkpoint state is cleaned up and non-draft local leads are marked as synchronized. The user document and Firebase Authentication account remain. Local CRM data and local drafts are not deleted.

**Important:** Deleting cloud backup does not necessarily disable automatic sync. A later manual backup, eligible change, synchronization from this or another device, or import can upload local records again. If you want cloud copies to remain removed, first turn off automatic sync on relevant devices, avoid uploading records again, and separately remove unwanted local/exported copies. Check that Cloud Backup deletion completed. If you also want to remove legacy cloud drafts or close the account, request full [Account Deletion](account-deletion.md) or contact support.

If the operation fails or is interrupted, some cloud documents may remain. Do not rely on a partial operation as confirmation of complete deletion.

## 6. Drafts, backups and reports

Drafts are device-local in the current CRM workflow but may be included in an explicit JSON backup. Delete a draft from the applicable draft/lead screen or delete the active local workspace when appropriate. Historical cloud drafts that predate the local-only policy are not silently erased by Delete Cloud Backup; full registered-account deletion includes the account's cloud lead documents.

JSON backups may include sensitive CRM information, timestamps, archived records, drafts and manual call history. PDF reports may include names, mobile numbers, relationships and health-condition labels. Deleting records in the app does not automatically update an existing PDF or JSON file.

Find and remove copies from Android Downloads, app-private downloads where accessible, messaging apps, email, cloud drives, shared folders, other devices, printed reports and recipient storage. Clear clipboard contents if you copied a lead summary. If information was opened or sent through WhatsApp or another application, use that service's own controls or contact its recipient. The app cannot recall previously shared data.

## 7. Retention and other devices

Local records remain until they are removed from their workspace or app storage. Cloud records remain until successfully removed or updated. Deletion markers, pending changes and conflict information may remain while synchronization requires them; limited markers help prevent deleted records from being restored.

Disabling synchronization or signing out is not a wipe. Android system backups, the Firebase SDK's local offline cache, the provider's residual service records and copies on other devices may remain. No fixed seven-day grace period or guaranteed provider-backup deletion time applies. For more information, see [Privacy Policy, Retention and Deletion](privacy-policy.md#11-retention-and-deletion).

Clearing the app's Android storage or uninstalling removes local app-private content on that device under normal Android behavior, but may also erase other local workspaces or preferences. It does not remove your cloud records or Firebase Authentication account.

## 8. Request specific data deletion outside the app

If you cannot access the app or need help deleting particular data, [email a data deletion request](mailto:lifefresh101@gmail.com?subject=Data%20deletion%20request%20%E2%80%94%20LifeFresh%20QuickNote%20Pro).

- Email: **lifefresh101@gmail.com**
- Subject: **Data deletion request — LifeFresh QuickNote Pro**
- Include your account email if one exists, sign-in method, and the category of data you want removed (for example, a specific lead, cloud backup, guest data or an entire account).
- Use only enough non-secret information to identify the request. Do not attach a complete sensitive CRM database merely to describe it.
- Support must verify ownership or authority before taking deletion action. Do not provide passwords, OTPs, authentication tokens or API keys.

For a customer's data stored by another business user, you may also contact that business to request correction or removal. If you request help from LifeFresh Pro, provide only the information necessary to assess the request.

Email requests require verification and processing. Requesting deletion is not confirmation of completion. Contact support regarding progress, applicable retention exceptions or partial failure. For the entire account, use the [Account Deletion](account-deletion.md) instructions.

[Privacy Policy](privacy-policy.md) · [Account Deletion](account-deletion.md) · [Terms of Use](terms-of-use.md) · [Legal information](README.md)
