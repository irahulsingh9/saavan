# Saavan Music

Free, open-source, self-hosted music platform. Server code and Android code are private. This public repo only holds the shared server link and project info.

Permanent server link for all users: https://saavan-server.onrender.com

## Description

Saavan Music lets you run your own music server and play music from an Android app. No domain needed, no third-party auth, no vendor lock-in. Developer: Rahul Singh.

## Features

Live now:
- Phone + OTP login (self-hosted).
- JWT access and refresh tokens.
- Music streaming with HTTP Range support.
- Encrypted token storage in the Android app.
- Free Render hosting and Cloudflare tunnel (no domain).

Coming soon:
- Full music player, library, playlists, search.
- Offline download.
- Real SMS sender for public users.

## FAQ

Q: Where is the code?
A: The server and Android repos are private. This repo only shares the public link and config.

Q: Do I need a domain?
A: No. Use the free Render link or a Cloudflare quick tunnel.

Q: Where do I download the app?
A: From the Android repository's GitHub Releases page (APK). Allow "Install unknown apps" on your phone.

Q: How do I change the server link?
A: The app reads app-config.json from this repo on first run. Users can also type their own link.

Q: Is my data sent to any third party?
A: No. Everything runs on your own server and database.

## Developer

Developer: Rahul Singh
GitHub: https://github.com/irahulsingh9

## License

MIT (see LICENSE). Additional licenses are in the server and Android repositories.
