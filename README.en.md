<p align="center"><a href="README.md">Français</a> · <b>English</b></p>

<p align="center"><a href="https://ko-fi.com/mortyfly"><img src="https://img.shields.io/badge/Ko--fi-support%20Declic-FF5E5B?logo=ko-fi&logoColor=white" alt="Support Declic on Ko-fi"></a></p>

<p align="center"><img src="images/en/01-home.png" alt="Declic: your PC, one click away" width="100%"></p>

# Declic

**Shortcuts, remote control and automations for Windows, with your phone as a sidekick.**

Declic brings together in one lightweight app what usually takes several
tools: shortcuts built without code, a remote on iPhone, iPad or Android,
keyboard search, a clipboard shared with the phone, and automations that
run on their own.

<p align="center">
  <a href="https://github.com/Mortyfly/declic-versions/releases/latest/download/Declic.exe"><b>⬇ Download Declic for Windows</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/Mortyfly/declic-versions/releases/latest">Release notes</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/Mortyfly/declic">Source code (GPL v3)</a>
</p>

<p align="center">
  <a href="https://declic.run/en/"><img src="video/apercu-en.jpg" alt="Video" width="100%"></a><br>
  <sub>▶ 78-second video tour: <a href="https://declic.run/en/">the Declic website</a></sub>
</p>

> Declic is in **beta**. No account, no sign-up, no ads.

---

## Your phone becomes a remote

Live keys and screens: what's playing, OBS scenes, volume, PC performance.
Nothing to install on the phone: scan a QR code and the page opens. Pages
are laid out freely, and tablets get a full-screen mode.

<img src="images/en/02-remote.png" alt="Remote on phone and tablet" width="100%">

## Shortcuts, no code

Stack a few steps (close an app, show a notification, wait, play music…)
then run it all with a click, a keyboard shortcut or the phone. About 150
ready-made templates give a head start.

<img src="images/en/03-shortcuts.png" alt="Shortcut editor" width="100%">

## Launch anything from the keyboard

**Ctrl + Alt + Space**, a few letters, Enter: shortcuts, apps, files, maths
and web search, from anywhere in Windows.

<img src="images/en/04-search.png" alt="Keyboard search" width="100%">

## PC and phone, working together

Shared clipboard with history, photos and files both ways, and documents
photographed on the phone that land on the PC as PDFs. Everything goes over
the home Wi-Fi, with no cable and no outside server.

<img src="images/en/05-pc-phone.png" alt="Clipboard and file sending" width="100%">

## Works with your apps

OBS, Discord, Steam, Home Assistant, Philips Hue and more, driven from
shortcuts and the phone. Each connection is turned on only when needed, and
new connections can be imported.

<img src="images/en/06-connections.png" alt="App connections" width="100%">

## It runs on its own

Headset plugged in, a set time, a game opening, the charger unplugged, a
file arriving: the right shortcut starts by itself. Nothing runs until it
is switched on, and a log keeps track of what happened.

<img src="images/en/07-automations.png" alt="Automations" width="100%">

## Powerful, never cluttered

Only the useful modules show up: pick a profile on first launch (The
essentials, Gaming and streaming, Work and study, All) and adjust it any
time. Nothing is deleted without asking: 30-day bin and undo. And Clic, the
mascot, wanders around the app (or can be switched off in the settings).

<img src="images/en/08-a-la-carte.png" alt="Template gallery and profiles" width="100%">

---

## Install

1. [Download `Declic.exe`](https://github.com/Mortyfly/declic-versions/releases/latest/download/Declic.exe)
   and keep it in a fixed folder (for example `Documents\Declic`).
2. Double-click it. The file is not signed yet, so Windows shows a warning:
   "More info" › "Run anyway".
3. The firewall asks for network access: tick "Private networks" (this is
   what lets the phone reach the PC).
4. The welcome assistant suggests a profile and pairs the phone with a QR
   code.

Updates then install from the app in one click (Settings › Updates). The
SHA-256 fingerprint of each version is published next to the exe.

**Requirements**: Windows 10 or 11. Phone: iPhone, iPad or Android, on the
same Wi-Fi as the PC. Interface in English and French (follows the Windows
language, can be changed in the settings).

## Privacy

No account, no usage statistics, no trackers. Shortcuts and settings stay on
the PC; the phone connects straight to the PC over the local network.
Details: [privacy policy](PRIVACY.md).

## Create & share

- **Shortcuts**: each one exports to a `.declic` file that installs by drag
  and drop onto Declic.
- **Connections**: any app with an API can be controlled with a plain JSON
  file (`.declicplugin`), no program needed. Guide:
  [build a connection](https://github.com/Mortyfly/declic/blob/main/src/web/dev/CONNECTIONS.md).
- **Forum**: shared shortcuts, ideas and questions in
  [Discussions](https://github.com/Mortyfly/declic-versions/discussions).
  Bugs go to [Issues](https://github.com/Mortyfly/declic-versions/issues).

## Say thanks

Declic is free and will stay free. If it's useful, [a coffee on
Ko-fi](https://ko-fi.com/mortyfly), any amount, is a way to say thanks.

## Code signing policy

Free code signing provided by SignPath.io, certificate by SignPath
Foundation (being set up). Roles, builds and privacy:
[code signing policy](CODE_SIGNING_POLICY.md).

---

<sub>Declic is published by MortyFly. This repository hosts the released
versions and the website; the source code lives in <a href="https://github.com/Mortyfly/declic">Mortyfly/declic</a> (GPL v3); third-party app names and logos belong to their owners.</sub>
