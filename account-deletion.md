# Account Deletion — LifeFresh QuickNote Pro

**Developer:** LifeFresh Pro  
**Application ID:** com.lifefreshcrm.pro  
**Applicable release:** 1.0.1 (version code 4)  
**Last updated:** December 18, 2026  
**Deletion and privacy contact:** [lifefresh101@gmail.com](mailto:lifefresh101@gmail.com)

## 1. Request deletion outside the app

You can request deletion of your LifeFresh QuickNote Pro account and associated app data even if you cannot sign in or have uninstalled the app.

**[Email an account deletion request](mailto:lifefresh101@gmail.com?subject=Account%20deletion%20request%20%E2%80%94%20LifeFresh%20QuickNote%20Pro)**

- Email: **lifefresh101@gmail.com**
- Subject: **Account deletion request — LifeFresh QuickNote Pro**
- Include the email address associated with your account, whether you used email/password, Google Sign-In or guest mode, your app version if known, and whether you want the entire account and associated data deleted.
- If you used guest mode and have no registered email, describe the guest session and any non-secret identifying information you have. Support may need additional evidence to establish which anonymous account belongs to you.

Send from the account email address if available. If you cannot access it, explain this in your message. Account ownership or authority must be verified before destructive action. Support may need to contact you for additional non-secret verification. **Never send your password, OTP, Google authentication code, API key or authentication token.**

You do not have to reinstall the app merely to submit a deletion request. Email requests require identity verification and processing by support; completion time depends on verification and the operations needed. Ask support about applicable timing or follow up if you have not received a response. A request is not proof that deletion has completed.

## 2. Delete a registered account in the app

1. Open **LifeFresh QuickNote Pro** and sign in to the account you want to remove.
2. Go to **Settings → Account & Data**.
3. Select **Delete Account** in the Danger Zone.
4. Read the warning and export any records you are entitled to retain before proceeding.
5. For an email/password account, enter the current password and select **Delete Permanently**. For Google Sign-In, select **Verify & Delete** and complete identity verification.
6. Keep the app open and connected until it reports completion or an error.

This deletes the LifeFresh QuickNote Pro Firebase sign-in account, not your entire Google account or your email mailbox.

**Deletion begins after confirmation and successful re-authentication. There is no scheduled seven-day cancellation or grace period.** Before confirming, you can cancel. Once deletion operations have started, there is no guarantee that completed steps can be reversed.

### Actual deletion process

The app performs the following steps:

1. Checks that the correct registered account and local workspace are active and re-authenticates the user.
2. Disables automatic synchronization, cancels applicable pending sync work, reminders and alarms.
3. Deletes the account's Firestore lead documents, including legacy cloud drafts and deletion markers, in batches, then deletes the associated Firestore user document.
4. Deletes the account's local CRM records, manual call history, prior AI chats, sync data and account-scoped credentials/preferences on the current device.
5. Deletes the Firebase Authentication account.
6. Clears the active workspace/session marker.

These are separate steps, not one all-or-nothing transaction across the device and cloud. Network failure, authorization failure, account changes or other errors may leave a partial deletion. Wait for the success result. Read any failure message and retry the applicable operation or contact support. If cloud and local records have already been removed but account deletion fails, sign in again if possible and retry; do not assume that removed records can be recovered.

## 3. Guest mode

Guest mode creates an anonymous Firebase Authentication identity, even though its CRM data is local and registered-account cloud features are unavailable.

The registered-account **Delete Account** operation is not available to anonymous guests in this release. To remove guest CRM records, use **Settings → Cloud Backup → Local Backup & Files → Delete Local Data** when available. This does not itself delete the anonymous Firebase Authentication identity. Clearing app storage or uninstalling also removes app-private local data, but does not necessarily remove the Firebase identity.

For removal of the anonymous identity or assistance when guest data is inaccessible, use the email request above. Verification can be more difficult when no email is associated with the guest identity. Do not send any authentication secrets.

## 4. Information covered by full account deletion

When the in-app registered-account deletion process completes successfully, it removes the account's application-controlled cloud data and targeted local account data, including:

- Firebase Authentication sign-in account and related application account access;
- Firestore user document and CRM lead documents, including names, phone numbers, relationships, optional health-condition fields, notes, reminders, statuses, legacy cloud drafts and deletion markers;
- local lead records, drafts, archived records, notes, reminders and manual call-history rows;
- pending sync changes, conflicts, checkpoints and account-scoped lead synchronization metadata;
- local AI chat sessions/messages and account-scoped AI credentials retained from prior versions;
- applicable account-specific sync and deletion preferences and active workspace state.

Reminders and alarms for the account are stopped or canceled as part of preparation.

## 5. What may remain and how to remove it

Full account deletion is not a wipe of every device or third-party service. The following can remain:

- exported JSON backups and PDF reports, including files in public or private Downloads;
- copies imported on other devices, shared through messaging, copied to the clipboard, emailed, printed or saved to a third-party drive;
- remaining local copies on other devices that are not running the deletion operation;
- device-wide settings, custom alarm audio and app-generated device identifiers;
- Firebase SDK caches and provider-managed authentication, security, service or residual backup information, subject to the provider's retention and cleanup;
- support correspondence and information required for legitimate legal or security purposes where applicable.

Delete exported copies separately. To remove remaining app-private information from your device, clear the app's storage through Android settings or uninstall it; this removes local workspaces and settings on that installation, so save any other account's necessary data first. This is not a substitute for requesting cloud or Firebase account deletion.

Providers and recipients independently control information already sent to them. No specific provider-backup purge period is promised. If any data must be retained for a legitimate legal obligation, contact support about the information and reason applicable to your request.

## 6. Account deletion versus narrower deletion

If you only want to remove a lead, manual call history, local workspace or cloud CRM backup, see [Data Deletion](data-deletion.md). Deleting cloud backup, signing out or uninstalling alone does not delete your registered account. Local data reset also does not remove every credential, setting or SDK cache.

Once the registered account and associated app-controlled data have been successfully deleted, the app has no built-in account recovery or undo mechanism.

## 7. Contact and related information

Email [lifefresh101@gmail.com](mailto:lifefresh101@gmail.com) for account deletion, verification assistance, partial deletion or privacy questions. For a request limited to particular data, use the subject **Data deletion request — LifeFresh QuickNote Pro**.

[Privacy Policy](privacy-policy.md) · [Data Deletion](data-deletion.md) · [Terms of Use](terms-of-use.md) · [Legal information](README.md)
