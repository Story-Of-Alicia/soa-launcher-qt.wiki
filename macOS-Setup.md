This page walks through the first-time setup of the Story of Alicia Launcher on macOS.

The launcher handles most of the setup for you. This page follows the setup screen by screen and explains the choices that actually matter.

**macOS support is experimental.** Apple Silicon is the recommended Mac setup. Intel Macs can run the launcher, but running Alicia on Intel macOS has not been verified.

> This guide assumes you have already installed the launcher. If not, see [[Installing the Launcher]] first.

## 1. Choose your language

The first thing the launcher asks for is your language.

Pick whichever language you want to use. You can change it later from the hamburger menu.

If your language is missing, use the translation link on this screen if you want to help add it.

![Language selection](images/01-language.png)

## 2. Choose how you want to run Alicia

Alicia is a Windows game, so on macOS it needs a Wine-based runtime.

The launcher checks for installed Wine runtimes and recommends one if available. You can choose **Use This Setup** or **Choose My Own** to select a runtime manually.

Unlike Linux, macOS only has the Wine setup option. There is no Proton or UMU selection.

![Easy Setup](images/02-easy-setup-macos.png)

## 3. Set up Wine

Open the section for your Mac. Both use the launcher's Wine selection menu, but the runtime you install is different.

<details>
<summary><strong>Apple Silicon - Game Porting Toolkit (recommended)</strong></summary>

Game Porting Toolkit (GPTK) is the recommended runtime for Apple Silicon Macs running macOS 14 Sonoma or newer. The distribution below recommends 16 GB of RAM or more.

**Install Rosetta 2**

Open Terminal and run:

```bash
softwareupdate --install-rosetta --agree-to-license
```

If Rosetta is already installed, you can skip this. The launcher itself is universal, but the GPTK runtime needs Rosetta.

**Install Game Porting Toolkit**

1. Download a compatible release from [Gcenx's Game Porting Toolkit releases](https://github.com/Gcenx/game-porting-toolkit/releases).
2. Open the downloaded archive to extract **Game Porting Toolkit.app**.
3. Move the extracted app into your **Applications** folder.
4. Return to the launcher and let it check for the runtime again.

If GPTK is detected, select **Use This Setup**. Otherwise, choose **Choose My Own** and select Game Porting Toolkit from the Wine menu.

![Wine setup](images/04-wine-menu-macos.png)

Winetricks is not required for GPTK. If the launcher incorrectly asks for it, see [[Known Issues]].

After clicking Continue, move on to choosing where the Wine prefix should be created.

</details>

<details>
<summary><strong>Intel Mac - Wine (experimental)</strong></summary>

Intel Macs do not use Rosetta 2 or the Apple Silicon GPTK distribution above.

1. Install a compatible macOS Wine runtime from [WineHQ](https://www.winehq.org/download), or use an existing Wine installation.
2. If your Wine setup needs Winetricks, install [Homebrew](https://brew.sh/) first if necessary:

   ```bash
   /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
   ```

   Then install Winetricks:

   ```bash
   brew install winetricks
   ```

3. Return to the launcher and choose **Choose My Own**.
4. In the Wine menu, select your Wine app, executable, or installation folder.

![Wine setup](images/04-wine-menu-macos.png)

After clicking Continue, move on to choosing where the Wine prefix should be created.

Alicia has not been verified to run on Intel macOS.

</details>

## 4. Choose where to create the Wine prefix

Choose where the launcher should create the Wine prefix used by Alicia.

The default location is recommended. If you choose another folder, make sure your user account can write to it.

![Wine prefix location](images/05-prefix-setup-macos.png)

## 5. Choose where Alicia should be installed

Choose where you want the game files to be stored.

The default location is fine for most people. If you choose another folder or drive, make sure your user account can write to it.

![Game installation path](images/06-game-install-macos.png)

The launcher will download and install the Story of Alicia game files.

Let it finish before continuing.

## 6. Read and accept the rules

Before signing in, read the Story of Alicia rules and confirm that you have reviewed them.

![Rules](images/07-rules.png)

## 7. Sign in

The launcher will open the Story of Alicia login page in your browser.

Sign in there, then allow your browser to open the `soa://` link when it asks. That sends the login back to the launcher.

![Sign in](images/08-sign-in.png)

## 8. You are ready to play

Once setup is complete, you will reach the main launcher screen. Press **Enter the playtest**.

![Launcher ready](images/09-ready.png)

If something goes wrong after setup, see [[macOS Troubleshooting]].
