# Privacy Policy — GameSaveCloud

**Last updated:** December 15, 2026

**GameSaveCloud** ("the Application") is an independent desktop utility built to help PC gamers back up and synchronize their game save files. Your privacy is a core priority, and this policy explains how your data is handled.

## 1. Data Collection & Storage
* **No External Servers:** GameSaveCloud does not operate any central servers and does not collect, track, or sell personal information, analytics, or telemetry.
* **Local Storage:** All application settings, registered game paths, and authentication tokens are stored locally on your Windows PC inside `%APPDATA%\GameSaveCloud`.

## 2. Google Drive API Usage (`drive.file` Scope)
When you choose to connect your Google Drive account:
* **Restricted Access:** GameSaveCloud uses the non-sensitive `https://googleapis.com` OAuth scope. This strictly limits access to **only the `GameSaveCloud` folder and save backup archives created by the Application itself**.
* **No Access to Personal Files:** The Application cannot view, read, modify, or delete any other files, photos, or documents stored in your Google Drive.
* **Revoking Access:** You can disconnect your account or revoke access at any time via your [Google Account Permissions](https://google.com) page or by deleting your local `token.json` file.

## 3. Local & Third-Party Cloud Folders
If you choose to use local storage or desktop sync folders (such as OneDrive, MEGA, or Dropbox), GameSaveCloud simply reads and writes `.zip` backup archives directly to the local directory you select on your computer.

## 4. Contact
If you have any questions about this Privacy Policy, please contact the developer at: **nespaisgamer@hotmail.com**

