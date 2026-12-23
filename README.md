![zeroclient_gui graphical client component](assets/validity-wallet-desktop-staking-download-app-banner.png)

# zeroclient_gui

The graphical client component for Validity network tooling. The downloads below are the companion Validity Wallet desktop app.

<p align="center"><a href="https://github.com/validitycoin/validity-wallet/blob/HEAD/LICENSE"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/validitycoin/validity-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v13.2.1.1

<p align="center"><a href="https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`validity-wallet-v13.2.1.1-windows.exe`](https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`validity-wallet-v13.2.1.1-macos.dmg`](https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`validity-wallet-v13.2.1.1-linux.zip`](https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-linux.zip) |


## What this repository does
zeroclient_gui provides the graphical client layer for Validity network tools. It gives a desktop window for the actions that network users repeat, such as checking a wallet connection, viewing chain status and starting a task that runs against Validity data. The component is part of the wider Validity tooling that sits beside the official Validity Wallet desktop client. Validity Wallet itself holds private keys in wallet.dat, downloads and verifies the Validity chain and stakes VAL while it is open, synced and unlocked. The companion desktop app on this page is the wallet that end users run for receiving, sending, staking and the VAL to USDT swap. Tools in this repository support the workflows around that client, including the connection to Validity network services and the status screens that users read while a task runs.

The component follows the same Validity (VAL) network that started as Radium (RADS) and moved to the Validity name at a 1:1 rate. Releases of the companion wallet list files for Windows, macOS and Linux with SHA-256 checksums, and the current release tag is v13.2.1.1.

## Who uses it
Developers and integrators use zeroclient_gui when they need a graphical front end for Validity network tasks. Desktop users use it to see the state of a local connection or a background action without working from a command line. The value for this audience is a clear window over Validity data and a short path from a status screen to the next action. Node operators and support teams also use a graphical component to confirm what a user sees on screen when they report a problem with a wallet or a network tool.

The repository is not the place to hold keys. For holding, staking and swapping VAL, use the official Validity Wallet release for your operating system, which keeps private keys on your own computer under a password you choose. A developer can run the graphical component against local test data while the real wallet stays on a separate machine with its own backup.

## Setup
To use the graphical component, start with a desktop system that has a graphical environment and a working connection to the Validity network. Install the companion Validity Wallet desktop app from the official release page so the wallet side of the setup is present. Then open the zeroclient_gui source in your development environment and follow the build files in the repository for the interface toolkit on your system.

Keep the Validity data folder in place when you update the companion wallet. The v13.2.1.1 build shows the data folder during setup, adds a reindex prompt for a damaged block database and includes the fee fix near block 5312140. If a connection screen reports no peers, check the network and firewall before you rebuild the interface component.

When a user reports a problem, compare the version in the About screen with the current release tag on the official release page. An older build can miss the fee fix and the reindex prompt, and the update guide walks through the backup, uninstall and reinstall steps without removing wallet.dat. Confirm the SHA-256 value of the companion installer before you install it on a support machine, and keep a separate wallet file for testing so a real balance stays out of the development setup.

## Contents
The repository groups the interface code for the graphical client, the integration code that connects the window to Validity network services, and the build and packaging files that produce a runnable desktop component. Documentation in the repository covers the screens and the setup path for developers. The companion wallet release files, banners and badges live with the main app repository so the download block on this page points at the same official files.

Use the guides in the Validity wallet hubs for the tasks behind the interface: installation on each desktop system, wallet.dat backups, staking setup, sync repairs and explorer checks. Those guides link the current release so a developer and an end user read the same version.

## Documentation and license
The main documentation for end users is the Validity Wallet README at <a href="https://github.com/validitycoin/validity-wallet">validitycoin/validity-wallet</a>. The companion app downloads are listed in the download block above, and every release file is published with its SHA-256 value on the <a href="https://github.com/validitycoin/validity-wallet/releases/latest">release page</a>.

The Validity Wallet desktop app is free and open source under the MIT licence, and the full licence text sits in the main repository. For wallet tasks in plain words, start with the <a href="https://github.com/validitycoin/validity-wallet-guide">Validity Wallet guide hub</a> and the <a href="https://github.com/validitycoin/validity-core-help">Validity Core help hub</a>.
