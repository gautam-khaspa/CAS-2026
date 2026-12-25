# CAS Part-II working copy

A form for each user and a dashboard for the administrator. This is not the official CAS website.

| File | Use |
|---|---|
| `index.html` | The form. Everyone opens the same address and starts with their name and CAS number |
| `admin.html` | The dashboard |
| `config.js` | Holds the web app URL |
| `Code.gs` | Goes into Google Apps Script, where submissions are stored in a private Google Sheet |

## 1. Google setup (once)

1. Open https://script.google.com and create a new project.
2. Delete the sample code, paste all of `Code.gs` and save.
3. Choose `setup` in the function list and press **Run**. Allow the access Google asks for.
4. Open the **Execution log**. Copy the admin key and keep it private. The log also has the link to the submissions sheet.
5. Press **Deploy > New deployment**, choose **Web app**, and set:
   - Execute as: **Me**
   - Who has access: **Anyone**
6. Press **Deploy** and copy the web app URL. It ends with `/exec`.

## 2. GitHub setup (once)

1. Paste the web app URL into `config.js`.
2. Upload `index.html`, `admin.html` and `config.js` to a repository.
3. Open **Settings > Pages**, choose **Deploy from a branch**, then your branch and `/ (root)`.

Never put the admin key, user links or submitted details in the repository.

## 3. Daily use

1. Open `admin.html` on your GitHub Pages address and enter the admin key. With **Remember the key on this device** ticked, it opens directly next time. **Sign out** removes the saved key.
2. Send everyone the form address, which is the same address without `admin.html`. Applications appear in the dashboard when users start.
3. Press **View / Edit** to open an application, change it and submit it again.
4. If someone changes device or loses their application, press **Copy link** and send it only to that person.

## Good to know

- Anyone who has the form address can start an application, up to 100 in total. Delete any you do not recognise.
- Anyone who has a user's personal link can open and change that application.
- If the admin key is seen by someone else, run `changeAdminKey` in Apps Script and copy the new key from the log.
- If you change `Code.gs` later, use **Deploy > Manage deployments > Edit > New version**, so the URL stays the same.
- Keep the Google Sheet private, and do not edit its Data or Link code columns.
