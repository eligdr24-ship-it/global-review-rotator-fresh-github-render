# Global Review Rotator 2.1 — Multi Premium Users

Routes:

- `/` — simple user page, only current text/link + actions.
- `/premium` or `/premium/mark` — Premium User 1: Mark.
- `/premium/james` — Premium User 2: James.
- `/premium/sophia` — Premium User 3: Sophia.
- `/premium/david` — Premium User 4: David.
- `/admin` — admin dashboard.

How it works:

- All users share the same master link list and text list.
- Links and texts are selected randomly from the remaining active pool.
- When any user clicks **Mark Done + Load Next**, that link and text are removed from the active pool for everyone.
- Each premium user's dashboard only shows that user's personal progress and history.
- Admin dashboard shows total system progress plus separate progress for every premium user.
- Excel export includes submitted history with user name/user ID and a Premium Users breakdown sheet.

Deploy on Render:

Build Command:
```bash
npm install
```

Start Command:
```bash
npm start
```

Environment variable:
```bash
ADMIN_PASSWORD=your-secret-password
```

Excel format:

Use two sheets:
- `Links` — column A contains links
- `Texts` — column A contains text suggestions


## Render Persistent Disk Version

This version keeps the same design and pages from your uploaded files.
Only storage was changed so the admin uploaded sheet stays active until the admin uploads a new one.

Render settings:

Environment Variables:
```bash
ADMIN_PASSWORD=your-secret-password
DATA_DIR=/opt/render/project/src/data
```

Persistent Disk:
```text
Mount Path: /opt/render/project/src/data
Size: 1 GB
```

Build Command:
```bash
npm install
```

Start Command:
```bash
npm start
```

After deploying, upload your Excel/CSV from the Admin page. The uploaded data will be saved on the Render disk and will not reset on restart or redeploy.
