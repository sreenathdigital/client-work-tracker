# Client Work Tracker

A mobile-first app for freelance digital marketers to track work across clients. It installs on your phone and works offline.

- **Board, next 7 days and list views.** Tasks have a client, type of work, priority, due date, hours, link and notes.
- **Repeating tasks.** Weekly or monthly tasks add the next one when you mark them done.
- **Client pages.** Each client has editable details, a monthly fee and payment day, contacts, and a shared folder.
- **Logins vault.** Passwords are encrypted on your device with AES-256-GCM. The key comes from your passphrase through PBKDF2 (310,000 rounds) and is never stored.
- **Social pages.** Add Instagram, Facebook, LinkedIn, YouTube, X, Threads, Pinterest and Google Business pages by handle or link.
- **Backup and restore.** Download a JSON file and restore it on any device. Passwords stay encrypted inside the backup.

Your data lives in the browser storage of the device you use, so nothing is sent to a server. Download a backup regularly, especially before you clear your browser or change phones.

## Publish with GitHub Pages

1. Push this folder to a GitHub repository.
2. On GitHub, open **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to *Deploy from a branch*, choose **Branch** `main`, and choose the `/ (root)` folder. Then click **Save**.
4. After a minute, the app is live at `https://<your-username>.github.io/<repo-name>/`.

## Install on your phone

- **Android (Chrome):** open the link, tap **⋮ → Install app** (or **Add to Home screen**).
- **iPhone (Safari):** open the link, tap **Share → Add to Home Screen**.

## Updating

Change `index.html`, then bump `VERSION` in `sw.js` (for example `cwt-v2`) so installed copies pick up the new files.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole app: markup, styles and script |
| `manifest.webmanifest` | App name, colours, icons, home-screen shortcut |
| `sw.js` | Service worker that caches the app for offline use |
| `*.png` | App icons, including a maskable icon for Android |

