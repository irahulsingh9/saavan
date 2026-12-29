# Saavan

[![Website](https://img.shields.io/website?url=https%3A%2F%2Firahulsingh9.github.io%2Fsaavan%2F)](https://irahulsingh9.github.io/saavan/) [![GitHub](https://img.shields.io/github/stars/irahulsingh9/saavan?style=social)](https://github.com/irahulsingh9/saavan)

**Live site:** https://irahulsingh9.github.io/saavan/

### Your music. Your server.

Saavan is a free, open-source, self-hosted music platform. You run the server, and the Android app plays your music. No domain is needed, no third-party auth, and no vendor lock-in.

Developer: Rahul Singh.

[Server (live)](https://saavan-server.onrender.com/) · [Android app](https://github.com/irahulsingh9/saavan-android) · [Server source](https://github.com/irahulsingh9/saavan-server) · [Releases](https://github.com/irahulsingh9/saavan-android/releases/latest) · [License](https://github.com/irahulsingh9/saavan/blob/main/LICENSE)

---

## How it works

Saavan is self-hosted. The server stores users and music. The Android app connects to the server link you give it.

- **Server.** Spring Boot. Phone + OTP login. JWT access and refresh tokens. Music streaming with HTTP Range support. Admin tools and an AI assistant.
- **Android app.** Kotlin. Phone + OTP login. Encrypted token storage with AES-256-GCM and Android Keystore. Automatic token refresh. You can change the server link in the app.
- **No domain needed.** Use the free Render link or a Cloudflare quick tunnel.

The music on your server plays in the app. Nothing is sent to a third party.

---

## Download

[Get the Android app](https://github.com/irahulsingh9/saavan-android/releases/latest)

Saavan runs on Android 8.0 and later. Each release has a signed APK:

| File | For |
| --- | --- |
| `saavan-<version>.apk` | All devices. Install over the old app. |

**Install.** Download the APK on your phone, open it, and allow "Install unknown apps" if Android asks.

Looking for the server? See [saavan-server](https://github.com/irahulsingh9/saavan-server).

---

## Features

### Server
- Phone + OTP login (self-hosted).
- JWT access and refresh tokens.
- Music streaming with HTTP Range support.
- Admin endpoints and pre-registration.
- AI assistant with verified Saavan facts.
- Free Render hosting.

### Android app
- Phone + OTP login.
- Encrypted token storage (AES-256-GCM with Android Keystore).
- Automatic access-token refresh and 401 retry.
- Server link box: paste or change your server link.
- Shared default server link fetched from a public config file on first run.
- About Saavan dialog with description and GitHub links.
- Logout with server-side refresh-token family revocation.

### Coming soon
- Full music player (play, pause, seek, queue).
- Library, playlists and search.
- Offline download.

---

## Server link

Permanent server link for all users: https://saavan-server.onrender.com

The app reads `app-config.json` from this repo on first run. Users can also type their own link.

---

## FAQ

**Q: Do I need to buy a domain?**
A: No. Use the free Render link or a Cloudflare quick tunnel.

**Q: Where is the code?**
A: Server code is in [saavan-server](https://github.com/irahulsingh9/saavan-server). Android code is in [saavan-android](https://github.com/irahulsingh9/saavan-android).

**Q: Where do I download the app?**
A: From the [Releases page](https://github.com/irahulsingh9/saavan-android/releases) of the Android repository.

**Q: How do I change the server link?**
A: The app reads `app-config.json` from this repo on first run. Users can also type their own link on the login screen.

**Q: Is my data sent to any third party?**
A: No. Everything runs on your own server and database.

---

## Support

Saavan is free and will always be. If it helps you, you can support the developer.

---

## Contribute

Bug reports, device testing, documentation and code are welcome. Start with the contribution guides in each repository:

- [saavan-server](https://github.com/irahulsingh9/saavan-server)
- [saavan-android](https://github.com/irahulsingh9/saavan-android)

When reporting a bug, include your Saavan version, Android version, device model and the steps to reproduce it.

---

## Credits

- Spring Boot for the server.
- Kotlin and Android for the client.
- Render for free hosting.
- Cloudflare for free tunnels.

---

## Developer

Developer: Rahul Singh
GitHub: https://github.com/irahulsingh9

---

## License

All licenses are primary: choose any one (see LICENSE and licenses/).
