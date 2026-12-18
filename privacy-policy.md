# Privacy Policy — LifeFresh QuickNote Pro

**Developer:** LifeFresh Pro  
**Application:** LifeFresh QuickNote Pro for Android  
**Application ID:** com.lifefreshcrm.pro  
**Applicable release:** 1.0.1 (version code 4)  
**Last updated:** December 18, 2026  
**Privacy and support contact:** [lifefresh101@gmail.com](mailto:lifefresh101@gmail.com)

[Request account deletion](account-deletion.md) · [Delete specific data](data-deletion.md) · [Terms of Use](terms-of-use.md)

## 1. What this policy covers

LifeFresh QuickNote Pro is a business customer relationship management (CRM) and productivity application. This policy explains the information handled by the app, its purposes, storage, recipients, security, retention and deletion options. It applies to registered accounts and guest workspaces.

The app helps users organize leads, contact details, notes, relationships, follow-up reminders, manual call outcomes and reports. It offers local backup and restore and optional cloud features for eligible registered accounts.

**This is not a medical, healthcare, wellness, diagnosis, treatment or emergency-response application.** Optional disease, health-condition and other-issue fields are customer information entered by users for CRM recordkeeping. They do not provide a clinical assessment, treatment recommendation or medication suggestion. Such information may nevertheless constitute sensitive personal or health data.

AI functionality is disabled in this release.

## 2. Information we handle

The information depends on how you use the app and what you enter.

| Category | Information and how it is obtained |
| --- | --- |
| Account and identity | Email address, display name when available, sign-in method, Firebase account identifier (UID), authentication and session information. Google Sign-In may supply the account email and profile information. |
| Authentication | Email/password credentials, Google identity verification information and authentication tokens are processed by Google Firebase Authentication as required for sign-in, account changes, re-authentication and account deletion. Passwords are not stored as plaintext fields in the CRM database. |
| Customer and lead records | Names, mobile numbers, relationships, lead status, notes, draft/archive status, record identifiers, creation and update times, and other information you enter or import. |
| Sensitive health-related information | Optional disease, health-condition and other-issue labels or descriptions. Notes may also contain health information you choose to enter. |
| Follow-ups and reminders | Reminder dates, times, notes, repeat settings, status and related timestamps. |
| Manual call history | Call times, selected call outcomes, notes, associated lead identifiers and last-call summaries. These are user-entered CRM records, not recordings or the phone's native call history. |
| Device and synchronization information | An app-generated synchronization device identifier, preferences, record versions, operation IDs, last-sync timestamps, pending changes, conflict information, and deletion markers needed for synchronization and troubleshooting. |
| Files and settings | User-selected JSON backup files, generated JSON and PDF exports, optional custom alarm audio, selected language and theme, and reminder/audio settings. |
| Prior AI data | Existing AI chat sessions, messages and previously configured API credentials may remain after an upgrade. AI features are disabled; these records are not used to generate AI responses in this release. |
| Support communications | Your contact email, message, details about the issue, deletion request and any information you deliberately provide when contacting support. |

The app does not request access to the device's contacts database, native call logs, SMS inbox, microphone, camera or precise location in the current app configuration. It does not record telephone calls. Its call button opens the Android dialer with the selected number; the user controls the call. Import and custom-alarm selection use Android's file picker rather than broad access to device storage.

The app is not intended to collect payment card details, government identity documents, passwords in CRM notes, or detailed clinical records. Do not enter or share them through CRM fields.

## 3. Why information is processed

Information is processed to:

- create and maintain your account or guest workspace;
- isolate workspaces and allow authorized users to manage their own records;
- display, search, filter, edit, archive and delete CRM records;
- schedule reminders, display notifications and play alarm audio;
- maintain manual call outcomes and last-call information;
- generate and restore backups, generate PDF reports and support sharing chosen by you;
- provide cloud backup, restore and synchronization when the applicable features are used;
- handle application and account settings, account security, support and deletion requests;
- prevent duplicate records, reconcile changes and resolve synchronization failures.

Customer records are not intended for advertising, targeted marketing by the app developer or sale. The app does not provide advertising or advertising-profile functionality in this release. Google and other services may process technical information for their own service operation, as described below.

You must have the lawful authority to enter information about other people, provide any legally required notices and obtain consent where required. Collect only what is necessary, especially when recording health information. Your use of CRM data for your own business purposes is your responsibility; this policy does not replace your obligations toward your customers.

## 4. Storage on the device

The app primarily stores CRM records in an app-private local database (Room). Local storage also includes call history, settings, synchronization state and, where present, prior AI data. Workspace records are associated with the relevant account identifier.

### Guest workspaces

Guest mode uses Firebase Anonymous Authentication; it is not a completely offline or unidentified account mode. Guest CRM records are kept locally. Guest users cannot use the app's cloud backup, cloud restore or automatic CRM synchronization. Explicit exports and sharing can still send guest information outside the app. If you later sign in, you may use the available guest-data migration flow to move or merge records into a registered workspace.

### Drafts and call history

Draft leads are intended to remain on the device and are excluded from current CRM cloud uploads and normal cloud restore. Drafts can be included in a JSON backup you explicitly create or in information you explicitly share. Legacy drafts already present in the cloud are not automatically removed by the current draft policy.

Full manual call-history entries remain in the local database and can be included in local JSON backups. They are not uploaded as a separate call-history collection. A lead's last-call timestamp and related lead data can be included in cloud synchronization.

### Signing out and account switching

Signing out is not deletion. The app stops the outgoing workspace's active reminders and clears its active-session marker, but its local and cloud records can remain so it can be used again. Do not rely on logout to erase sensitive information from a shared device.

## 5. Authentication and cloud services

### Google Firebase Authentication

Email/password sign-in, account registration, password reset, verified email change, Google Sign-In and anonymous guest authentication use Firebase Authentication. Re-authentication is required for the registered-account deletion flow and certain sensitive account changes.

Firebase may process account identifiers, email, display information, authentication tokens, IP address, app identifiers, platform/SDK details and authentication security information. Guest authentication also creates a Firebase identifier. These processes allow account operation, service maintenance and abuse prevention; they can happen even when automatic CRM sync is off.

### Google Cloud Firestore

Registered, non-anonymous users can choose **Cloud Backup**, **Cloud Restore** or **Automatic Sync**. Automatic sync is off by default. Eligible CRM lead records, including optional health-condition fields, phone numbers, notes, reminders, status and last-call summaries, can be stored in Firestore when those features are used. Cloud operations associate records and requests with the signed-in Firebase account. Record versions, timestamps, a generated synchronization identifier and deletion markers help prevent conflicts and accidental restoration of deleted records.

Cloud restore retrieves eligible records; deleted records and legacy cloud drafts are excluded from normal lead restoration. Sync and deletion may require multiple operations and server confirmation, and changes may not immediately reach other devices. A deletion may be queued until the next successful sync or backup operation.

Disabling Automatic Sync does not delete previously uploaded records, stop authentication, prevent manual cloud actions or guarantee that no Firestore request occurs. The app may read account information for legacy deletion-state checks and other account operations. Previously queued SDK operations may also complete when connectivity returns.

Firestore on Android uses local offline caching by default. Cached copies and SDK session or service metadata are separate from the app's Room database. Clearing the CRM workspace is not the same as clearing every SDK cache. The app's deletion flows do not guarantee immediate removal of every cached copy on every device.

For more about Google's handling of information, see [Firebase privacy and security](https://firebase.google.com/support/privacy), [Google Privacy Policy](https://policies.google.com/privacy), and [Firestore offline caching](https://firebase.google.com/docs/firestore/manage-data/enable-offline).

## 6. Permissions and Android features

The app uses the following permissions for its core functions. Availability depends on Android version, device settings and your choices.

| Permission or feature | Purpose |
| --- | --- |
| Internet and network-state access | Firebase sign-in, account operations, optional cloud features and network availability checks. |
| Notifications | Follow-up reminders and alarm notifications (permission requested on Android versions that require it). |
| Exact alarm scheduling | Schedule follow-ups at selected times when the operating system permits. |
| Foreground service and media playback | Play reminder sounds while a reminder is active, subject to Android restrictions. |
| Modify audio settings, vibration and wake lock | Support audible and vibrating reminders and alarm playback. |
| Receive boot-completed events | Restore eligible reminder schedules after restart and device unlock. |
| Android file picker | Read the backup or custom audio file you select; no broad storage permission is needed for this action. |
| Android share and dialer interfaces | Open a selected recipient app, share files or open the dialer at your request. |

Reminder notifications may show a customer's name and reminder note, including on the lock screen depending on Android settings. Protect your device, adjust notification visibility, and avoid putting sensitive details in reminder text. Custom alarm audio is copied to app-private storage for playback.

## 7. Backups, reports and sharing

### Local JSON backup and PDF reports

JSON exports are created when you select the backup or share action. They can include lead records, archived records, drafts, notes, reminders and manual call history. They are not full-device or full-account backups and do not include authentication passwords or AI API credentials. Do not assume they are encrypted. Keep them where only authorized people can access them.

PDF reports are generated on the device and include eligible active, non-archived and non-draft CRM records. Reports can contain names, mobile numbers, relationships and health-condition labels.

Files may be saved in Android Downloads through MediaStore, or in an app-private downloads folder on older supported Android versions. Temporary share files are staged in dedicated private directories. The app uses Android content URIs with limited read access for sharing. It applies file validation during import and removes some outdated temporary files; this does not guarantee that all prior copies are automatically deleted.

### Clipboard, calls and WhatsApp

- The call action hands the selected phone number to the Android dialer. Your phone or carrier handles the call independently of the app.
- The copy action can place a lead summary in the Android clipboard; other apps or device features may access that clipboard according to Android rules.
- Choosing the WhatsApp action can open WhatsApp or a browser using a web link containing the customer's phone number and a prefilled lead summary. The summary can include the name, phone number, relationship, disease/health labels, status, reminder details, notes and last-call information. Some of this information can reach WhatsApp's services or browser handling when the link opens, **before you confirm sending a message**. Only use this action when authorized to disclose these details; avoid it for sensitive records if that disclosure is not appropriate.
- If you deliberately share a JSON file, PDF or text, the recipient app, service or person can receive its contents. Their own privacy rules and retention apply. The app cannot recall such copies.

### Android system backup and device transfer

Android backup is enabled for permitted app settings, but the app's configured exclusions cover its local databases, sensitive account/sync preferences, AI credentials, private Downloads containing JSON/PDF exports and custom alarm audio for cloud backup and device transfer. Android or device-manufacturer behavior can vary. These exclusions do not control exported files in public Downloads, external cloud drives or data already shared elsewhere. Use explicit backup methods for CRM data you need to preserve.

## 8. Recipients and third-party services

The app uses or interacts with the following services for the purposes described above.

| Recipient | Purpose and information |
| --- | --- |
| Google Firebase Authentication and Google Sign-In | Account identification, registration, sign-in, re-authentication and account management; account and technical authentication information. |
| Google Cloud Firestore | Optional eligible CRM backup/restore/synchronization and account operations; account identifier, lead content (including health data if entered) and sync metadata. |
| Google Play and Android | App distribution, updates, operating-system services and supported on-demand language resources; app/device/service information as applicable. |
| User-selected phone, messaging, browser, clipboard or file-sharing destinations | Information passed through the corresponding action you initiate. WhatsApp may receive phone and lead-summary data as explained in Section 7. |
| LifeFresh Pro support | Messages and information you supply for troubleshooting, privacy inquiries or verified account/data deletion requests. |
| Authorities when legally required | Information that must lawfully be disclosed under an applicable legal obligation. |

Firebase Authentication and Firestore SDKs also process standard technical service information. Firestore requests made while signed in include the applicable authentication identifier. Service data is used to operate and maintain these services and assist security. See [Firebase's Android data-disclosure documentation](https://firebase.google.com/docs/android/play-data-disclosure).

Google's cloud infrastructure and other service providers may process information outside your country. The location of processing depends on the service and its configuration. No particular storage country or geographic restriction is promised here.

## 9. AI features

AI Chat, Agent Mode, AI voice assistant, AI speech input/output, web search through AI and model/API-key settings are disabled in version 1.0.1. The release is configured not to initiate AI-provider processing through those disabled features. CRM use does not require Gemini, Groq, OpenRouter or Tavily.

Existing local chat data and API credentials from earlier versions may be retained. Where applicable, prior plaintext credentials are migrated to device-bound encrypted storage using Android Keystore. The app does not need to send those credentials, chat prompts, audio or CRM records to AI providers to operate the disabled features. Account deletion attempts to remove account-scoped prior AI data and credentials; Delete Local Data clears local AI conversations but is not a credential wipe.

If AI is enabled in a later release, its purposes, recipients and controls must be separately described in the applicable updated policy. This policy does not authorize future AI transmission of customer or health information.

## 10. Security

The app uses Android app-private storage, account-scoped data access, authenticated cloud access and encrypted HTTPS/TLS transport. Android Keystore protects supported existing AI credentials. The app restricts generated-file sharing to designated locations and uses validation for imported data. The developer aims to limit sensitive information in routine diagnostic logging.

The CRM database and exported files must not be assumed to be independently encrypted end to end. No storage, device, authentication or transmission system can be guaranteed completely secure. Keep your device and account protected and avoid sharing sensitive exports or credentials. Contact support if you suspect unauthorized access.

## 11. Retention and deletion

Data retention depends on the type of data and which deletion or cleanup action you use. There is no scheduled seven-day grace period for account deletion in this release.

| Data | Retention and removal |
| --- | --- |
| Local CRM records, drafts, notes, reminders and call logs | Remain on the device until you delete the relevant record, complete applicable local/account deletion or clear app storage/uninstall. Logout alone does not erase them. Manual backups may persist separately. |
| Firestore lead records | Remain until successfully deleted, replaced or removed by a completed cloud/account operation. Turning sync off does not remove them. For individual deletions, limited deletion markers and sync metadata may remain to prevent resurrection of deleted records. |
| Account details and authentication data | Remain while the Firebase account exists, subject to successful account deletion and Google's own service retention. Guest accounts have separate limitations. |
| Sync state, settings and prior AI data/credentials | Remain as needed for account or app operation, successful sync/cleanup, full account deletion, or clearing app storage. Local CRM reset does not remove all settings, credentials or sync metadata. The app-generated device identifier and device-wide preferences can remain. |
| SDK caches and service records | May remain on the device or within provider systems according to SDK cleanup, device storage and provider retention practices. The app cannot guarantee immediate removal of provider backups or every cached copy. |
| Exported files, clipboard, chats and shared copies | Remain according to the storage location, destination or recipient. Account deletion does not recall copies already exported or shared. Delete these separately. |
| Support requests | May remain in the support mailbox or related records as needed to handle the request and any applicable legal or security obligations. Contact support for the information applicable to your request. |

Data required to be retained by an applicable legal obligation may be kept only for the relevant purpose and period. No blanket retention period or specific provider-backup purge time is promised.

### Request deletion

- **Full account and associated app data:** Registered users can open Settings → Account & Data → Delete Account, confirm and verify their identity. Deletion starts after successful verification; it is a multi-stage process and may fail. See [Account Deletion](account-deletion.md).
- **Individual leads, local data or cloud CRM data:** Use the controls described in [Data Deletion](data-deletion.md).
- **Outside the app:** Email [lifefresh101@gmail.com](mailto:lifefresh101@gmail.com) with the subject “Account deletion request — LifeFresh QuickNote Pro” or “Data deletion request — LifeFresh QuickNote Pro”. This option is available for requesting assistance without reinstalling the app. Identity/authority must be verified before deletion. Do not provide passwords, OTPs, API keys or authentication codes.
- **Guest users:** Local workspace reset is available; the registered-account deletion action is not available in guest mode. Removing local records does not necessarily remove the anonymous Firebase identity. Contact support for a request concerning that identity.

## 12. Your choices and rights

You can view and edit CRM records, delete individual leads, export authorized data, choose whether to use eligible cloud features, turn automatic sync off, change permitted device permissions, and request account or data deletion.

Depending on applicable law, you may have rights to access, correct, delete, restrict or object to certain processing, obtain portable information or withdraw applicable consent. Contact the privacy email to exercise these rights; reasonable verification may be required. Withdrawal does not erase copies already lawfully shared, but you can request appropriate deletion.

If your personal data was entered by another business user, you may also contact that business directly about its handling of your information. You can contact LifeFresh Pro for privacy-related assistance. Please do not send sensitive customer records unless needed and appropriately protected.

## 13. Children's privacy

LifeFresh QuickNote Pro is intended for professional and business productivity use, not for children to independently submit personal information. Do not use the app to collect children's information without the permissions and safeguards required by applicable law. If you believe a child's data has been handled improperly, contact support.

## 14. Changes and contact

This policy may change to reflect application functionality, services or legal requirements. The revised date and updated policy will identify the applicable release or scope. Review updates before using materially changed features.

For privacy inquiries, access, correction, deletion and support, contact **LifeFresh Pro** at [lifefresh101@gmail.com](mailto:lifefresh101@gmail.com).

[Account Deletion](account-deletion.md) · [Data Deletion](data-deletion.md) · [Terms of Use](terms-of-use.md) · [Legal information](README.md)
