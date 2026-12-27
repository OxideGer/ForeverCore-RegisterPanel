<div align="center">

<img src="images/forevercore-banner.png" alt="ForeverCore - Register Panel" width="860">

# Register Panel

**Players create their own account in the browser.**

![Status](https://img.shields.io/badge/status-released-4CAF50)
![For](https://img.shields.io/badge/for-ForeverCore-0078D6)
![License](https://img.shields.io/badge/license-GPL--2.0-8E6CC8)

</div>

A sign-up page that runs inside the worldserver. No PHP, no SOAP and no separate web server.

An optional module for [ForeverCore](https://github.com/Karrz1/ForeverCore), a server for WoW Forever.

## What it does

| | | |
|---|---|---|
| 📝 | **Sign-up** | Account name, password, done. In 10 languages |
| 🔑 | **Password help** | Change a password, or recover it with a one-time recovery code |
| 🚀 | **Join script** | Opens the launcher and enters the server's join code |
| 🛡️ | **Protection** | Proof of work, limits per IP address and strict security headers. Passwords are never stored or logged |
| 💬 | **Discord** | The Forever Discord bot can use the panel for its account commands |
| 🎨 | **Your look** | Own logo, background picture or video |

## What it needs

- Nothing else. **ForeverCore has included this module since 0.1.43**, so there is usually nothing to copy
- The Discord bot is not in this repository. It is in `contrib/discord_bot` of ForeverCore

## Install

The branch [dev-ForeverCore](https://github.com/OxideGer/ForeverCore/tree/dev-ForeverCore) already contains this module and everything it needs. With it, start at step 2.

1. Copy `src` and `tests` into your ForeverCore source folder
2. Configure with the module and build the worldserver:

   ```
   cmake -DBUILD_REGISTER_PANEL=1 ...
   ```

3. In `worldserver.conf.d`, rename `register_panel.conf.dist` to `register_panel.conf` and set:

   ```ini
   RegisterPanel.Enable = 1
   ```

Then open `http://<server-ip>:8088/`. Every extra is off by default and has its own switch.

## State

Used on a beta server, and its rules are covered by unit tests.

- Without `RegisterPanel.TLS.Enable = 1` and a certificate the page is plain http
- Keep the recovery key file secret and back it up

## More details

- [RegisterPanel](src/modules/RegisterPanel/README.md)

The notes in the module folders come from the ForeverCore source. Where they differ about testing, this page is newer.

## Credits and license

Made by Tempritscher (OxideGer) with the help of Claude Code.

Licensed under the [GNU General Public License, version 2](LICENSE), like TrinityCore and ForeverCore.

<sub>An unofficial fan project. Not affiliated with or endorsed by Blizzard Entertainment. World of Warcraft is a trademark of Blizzard Entertainment, Inc.</sub>
