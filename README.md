# yt4b Storage Desk

The Storage Desk at https://storage.ytforbrands.com, hosted on GitHub Pages.

- **This repo** only holds the sign-in screen (`index.html`). No data, page code or passwords live here.
- **Sign-in:** people type their @ytforbrands.com email, get a 6-digit code by email and stay signed in
  for 30 days. There are no passwords.
- **The page itself** is Index.html in the Apps Script of the "YT4B Storage" Google Sheet. After sign-in
  the site loads it from the "storage.ytforbrands.com website API" deployment. When Index.html or
  Code.gs changes, make a new version of that deployment too (Deploy → Manage deployments → edit →
  New version), as well as the original Google link's deployment.
- **The data** stays in the Google Sheet "yt4b Storage Desk data". Everyone at the company can view;
  the deployment's owner and the emails on its Editors tab can change things.
