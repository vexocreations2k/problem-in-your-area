# Area Complaint app

Needs Node.js 18 or newer and a MongoDB database: either MongoDB installed on your computer, or a free MongoDB Atlas cluster.

Install the packages once:

    npm install

By default the app connects to MongoDB on your own computer. For Atlas, set `MONGODB_URI` to the connection string Atlas gives you, in the same way as the settings below.

Mac or Linux:

    ADMIN_USER="admin" ADMIN_PASSWORD="choose-a-long-password" node server.js

Windows PowerShell:

    $env:ADMIN_USER="admin"; $env:ADMIN_PASSWORD="choose-a-long-password"; node server.js

Then open http://localhost:3000

- Complaints are saved in MongoDB, in the `area_complaints` database, `complaints` collection. Back up this database. An old `data/complaints.json` is copied in when the collection is empty.
- Only someone with the username and password can see complaints. Without both settings nobody can.
- Before putting it online, use HTTPS and a hosted database such as Atlas. Never put your connection string on GitHub.
- Behind a proxy, all visitors share one address, so the 10-per-10-minutes limit applies to everyone together.

## Upload to GitHub

1. Unzip the download.
2. On github.com, choose New repository, then create it.
3. Select "uploading an existing file".
4. Drag in everything inside the `area-complaint-app` folder, including `public` and `data`, then commit.

Never upload `data/complaints.json` (it holds names and phone numbers) or your password.

GitHub Pages cannot run this app, because it needs a Node.js server.

There is no staff screen on the page yet. View complaints in MongoDB Compass or Atlas.

## Put it on Render

1. Create a MongoDB Atlas cluster. Render cannot use MongoDB on your computer.
2. Upload the project to GitHub, including `render.yaml` and `package-lock.json`.
3. On Render, choose New, then Blueprint, and select the repository.
4. Enter `MONGODB_URI`, `ADMIN_USER` and `ADMIN_PASSWORD` when asked.
5. In Atlas, under Network Access, allow your Render service's outbound IP addresses.
