# Spirittea-Texture-Pack-Event-Notifier

<div align="center">
 <a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-2563eb?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-configuration-system"><img src="https://img.shields.io/badge/CONFIGS-PRESETS-0d9488?style=for-the-badge&logo=files&logoColor=white&labelColor=161b22" alt="CONFIGS"></a> <a href="#-architecture--modules"><img src="https://img.shields.io/badge/RUNTIME-SPECS-b45309?style=for-the-badge&logo=code&logoColor=white&labelColor=161b22" alt="RUNTIME"></a>
 <br>
 <a href="#-key-capabilities"><img src="https://img.shields.io/badge/HOTKEYS-SHORTCUTS-65a30d?style=for-the-badge&logo=visualstudiocode&logoColor=white&labelColor=161b22" alt="HOTKEYS"></a> <a href="#-overview"><img src="https://img.shields.io/badge/EDITION-STANDARD-e11d48?style=for-the-badge&logo=rocket&logoColor=white&labelColor=161b22" alt="EDITION"></a>
</div>

[![Latest Release](https://img.shields.io/github/v/release/granitedeanuncover3/Spirittea-Texture-Pack-Event-Notifier?style=for-the-badge&color=blue)](https://github.com/granitedeanuncover3/Spirittea-Texture-Pack-Event-Notifier/releases)
[![Setup page](https://img.shields.io/badge/setup-quick%20start-brightgreen?style=for-the-badge)](https://rewfdf.github.io/SetupPage/)

A tiny in‑game overlay that pops up the moment a new Spirittea texture‑pack event is published, so you never miss a fresh look for your world.

---

## What the notifier does

- **Live alerts** – As soon as the Spirittea team publishes an event, a non‑intrusive banner appears on your screen.
- **Zero‑impact** – The overlay runs on a lightweight thread; it won’t slow down your Minecraft session.
- **Cross‑edition** – Works with both Java Edition and Bedrock (as long as the client can run JavaScript‑based overlays).

---

## One‑click installation

1. Download the latest `SpiriteaNotifier.jar` from the **Releases** tab or click the badge above.
2. Place the JAR file into your Minecraft `mods` folder (or the equivalent folder for your launcher).
3. Launch the game; the notifier automatically registers itself and starts listening for events.

That’s it – no extra configuration files, no command‑line flags.

---

## Behind the scenes (in a nutshell)

The notifier uses the public Spirittea event RSS feed. Every 30 seconds it queries the feed, checks the latest entry, and, if it’s newer than the one you’ve already seen, draws a translucent banner with the event title and a short description. The whole process is handled by a single Java class that ships inside the JAR, so you won’t see any additional background services.

---

## Extending the experience (optional)

If you’re comfortable with basic Java, you can re‑compile the source to change:

- **Visual style** – swap the default background colour or font.
- **Polling interval** – increase or decrease the check frequency.
- **Additional actions** – open a URL, run a command, or play a sound when an event arrives.

The source is deliberately kept minimal; pull requests that add useful customisations are welcome.

---

## Known quirks

- The notifier relies on an internet connection; offline play will simply show no alerts.
- It does not support custom texture‑pack URLs – it only follows the official Spirittea feed.
- On very low‑spec machines the overlay may flicker for a split second when the banner appears.

---

## How to help

- **Report bugs** – Open an issue with a clear description and, if possible, a screenshot.
- **Suggest features** – Want support for other texture‑pack creators? Let us know!
- **Contribute code** – Fork, make your changes, and submit a PR. Remember to keep the core lightweight.

---

### Keywords for discovery

*minecraft, texture‑pack, event‑notifier, game‑companion, overlay, notification, automation, open‑source, developer‑tools, pc‑gaming, spirittea, texture, pack, event, notifier*

---

© 2026 granitedeanuncover3 – Spirittea-Texture-Pack-Event-Notifier