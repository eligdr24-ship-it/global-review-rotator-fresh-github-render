# Fresh Setup Guide — GitHub + Render

This package is ready for a NEW GitHub repository and a NEW Render Web Service.

## What this version does

- Keeps the same design/pages from your uploaded files.
- Admin uploads Excel/CSV from the Admin Dashboard.
- The uploaded sheet stays active until admin uploads a new sheet.
- Works with Render Persistent Disk.
- No Supabase needed.

## 1. Create new GitHub repository

1. Go to GitHub.
2. Click New repository.
3. Name it for example:
   global-review-rotator-live
4. Extract this ZIP on your computer.
5. Upload the extracted files to the GitHub repo.

Your GitHub repo must show these files at the top level:

```text
package.json
server.js
README.md
SETUP.md
CHANGES.txt
data/
public/
```

Do NOT upload the ZIP file itself.

## 2. Create new Render Web Service

1. Go to Render.
2. Click New +.
3. Choose Web Service.
4. Connect the new GitHub repository.
5. Use:

```text
Runtime: Node
Build Command: npm install
Start Command: npm start
```

## 3. Choose paid plan

Choose a paid Render plan that allows Persistent Disk.

## 4. Add Environment Variables

In Render, add:

```text
ADMIN_PASSWORD=choose-your-password
DATA_DIR=/opt/render/project/src/data
```

## 5. Add Persistent Disk

In Render, after creating the service:

1. Open the service.
2. Go to Disk.
3. Add Disk.
4. Use:

```text
Mount Path: /opt/render/project/src/data
Size: 1 GB
```

## 6. Deploy

Click:

```text
Manual Deploy → Clear build cache & deploy
```

## 7. Test

1. Open your Render URL.
2. Go to `/admin`.
3. Login with your ADMIN_PASSWORD.
4. Upload your Excel/CSV file.
5. Confirm the dashboard reads the uploaded data.
6. Redeploy the service.
7. Check again — the uploaded file should still be active.

## Excel format

Use two sheets:

- `Links` — column A contains links
- `Texts` — column A contains text suggestions

CSV also works if it contains URLs and text values.
