# Antigravity with any Secure Connection: Stable connectivity without drops or Error 400

[Русский](README.md) | [English](README.en.md)

<img align="right" src="assets/logo.png" alt="Antigravity Gateway" width="220" height="220">

**Antigravity Gateway** connects Antigravity, Antigravity IDE and CLI through YOUR preferred secure connection (Happ, Hiddify, v2ray, Xray, Clash, Nekoray, Sing-box, AdGuard, WireGuard and others), providing stable connectivity without drops or Error 400.

**Version:** 3.0.5  
**Author:** [CodoMagia](https://github.com/codomagia)  
**Community & Support (Telegram):** [t.me/codomagia/2](https://t.me/codomagia/2)  
**Support the author:** [Boosty](https://boosty.to/codomagia/donate)  
**Video review:** [YouTube](https://www.youtube.com/watch?v=ufLqwjEoKAE)

Download in [Releases](https://github.com/codomagia/Antigravity-Gateway/releases).

---

## Screenshot

![Antigravity Gateway](assets/screenshot.png)

---

### What does Antigravity Gateway do?

**Is Antigravity not working in Russia?** Are your requests going unanswered, failing to generate a response, or returning errors?

Antigravity Gateway helps you set up a reliable connection for Antigravity, Antigravity IDE and the CLI using your preferred secure connection. You can also use your own proxy or a paid proxy service to run Antigravity independently of your VPN.

### Which errors can Antigravity Gateway help resolve?

You may see this error when you send a request in Antigravity.

```text
Error: HTTP 400 Bad Request

{
  "error": {
    "code": 400,
    "message": "User location is not supported for the API use.",
    "status": "FAILED_PRECONDITION"
  }
}
```

This message means Google restricts API access from your region. Antigravity Gateway routes requests through your chosen secure connection or proxy. This may help users with Russian Google accounts get around regional restrictions without affecting other applications.

### Why use Antigravity Gateway?

- **Launch as usual:** after connecting Antigravity Gateway, launch IDE, AGI and Antigravity as usual.
- **Background operation:** the connected gateway keeps running after you close the window. You can turn off automatic tray startup in Settings.
- **Your choice:** use an available secure connection or the built-in proxy client.
- **Does not modify files** belonging to Antigravity or any other files. Antivirus software does not produce false positives with this method, so you do not need to add the program to antivirus exclusions.
- **Antigravity updates:** Gateway does not modify application files and continues working after an update.
- **Traffic isolation:** Antigravity Gateway routes Antigravity requests through the selected connection without changing browser or other application settings.

---

### Key Features:

- **Client discovery:** find available local proxy clients.
- **One-click connection:** configure applications and gateway startup.
- **Diagnostics:** external IP and country, Google server checks and an event log.
- **Desktop shortcut:** open Antigravity Gateway settings quickly.
- **Portable mode:** optionally keep settings next to the application.
- **Management console:** connect, disconnect, choose a proxy and check diagnostics using a menu or commands.

---

### Quick Start:

> **Updating:** disconnect Antigravity Gateway in the old version and close its interface before replacing files. Connect the gateway again after updating.

1. Download Antigravity-Gateway-3.0.5-windows-x64.zip from [Releases](https://github.com/codomagia/Antigravity-Gateway/releases).
2. Unpack the archive into a permanent folder and start your secure connection.
3. Run Antigravity Gateway.exe.
4. Select a client or enter a proxy address and click **«Подключить Gateway»** (Connect Antigravity Gateway).
5. Open the desired application normally. If Antigravity, IDE or CLI are already running, close their processes in Task Manager and restart them, or restart your PC. Click **«Отключить Gateway»** to disconnect.

> **Protocol tip:** if an HTTP proxy does not work well, try a SOCKS5 proxy provided by your client.

> **Note:** No installation required. Do not run from inside the ZIP. Apps may need restarting; in some cases Windows may need restarting.

---

## Settings and diagnostics

New installations store settings in the `data` folder next to the application. Updates preserve your existing profile. To move your settings, disconnect Gateway, change the Portable mode checkbox and save.

Use the custom proxy dialog to copy a complete proxy URL. Select Help to replay the walkthrough.

---

## Requirements

- **Windows:** Windows 10 or 11 (x64), with graphical and console interfaces.
- **Linux:** x64 and ARM64 builds with graphical and console interfaces. The graphical interface requires GTK 4 and WebKitGTK 6.0; XDG Autostart is used for startup. Instructions are included in the archive.
- **macOS:** Intel and Apple Silicon builds with graphical and console interfaces. The first launch of the unsigned app may require approval in security settings. Instructions are included in the archive.
- **Applications:** Antigravity, Antigravity IDE or CLI.
- **Connection:** a secure connection, a running proxy client, or an HTTP, HTTPS or SOCKS5 proxy.

Each archive includes a platform-specific `README.txt`. [First launch on macOS (video in Russian)](https://t.me/codomagia/2/3973).

---

## License

Copyright © 2026 CodoMagia. All rights reserved.
