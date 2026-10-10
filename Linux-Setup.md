This page walks through the first-time setup of the Story of Alicia Launcher on Linux.

The launcher handles most of the setup for you. This page follows the setup screen by screen and explains the choices that actually matter.

> This guide assumes you have already installed the launcher. If not, see [[Installing the Launcher]] first.

## 1. Choose your language

The first thing the launcher asks for is your language.

Pick whichever language you want to use. You can change it later from the hamburger menu.

If your language is missing, use the translation link on this screen if you want to help add it.

![Language selection](images/01-language.png)

## 2. Choose how you want to run Alicia

Alicia is a Windows game, so on Linux it needs Wine or Proton.

### Proton through UMU - recommended

This is the option I recommend for most people.

Using Proton through UMU gives the launcher a more predictable runtime that is easier for us to test and support across different Linux distributions. You do **not** need Steam installed.

If UMU Launcher is not already installed, you can get it from the official project:

- [UMU Launcher releases](https://github.com/Open-Wine-Components/umu-launcher/releases)

### Wine

You can also use a normal Wine installation from your system.

This is useful if you already have a Wine setup you want to use, or if you prefer managing the runtime yourself. Wine works, but versions and patches can differ quite a bit between distributions.

For Wine setup, you will also need Winetricks.

- [Wine downloads](https://www.winehq.org/download)
- [Winetricks](https://github.com/Winetricks/winetricks)

If your distribution already provides Wine and Winetricks through its package manager, using those packages is usually the easiest option.

![Easy Setup](images/02-easy-setup.png)

## 3. Set up Proton or Wine

What you see here depends on what you chose above. Open the section for the runtime you picked.

<details>
<summary><strong>Proton through UMU</strong></summary>

You can let the launcher install Proton through UMU, or select a Proton runtime you already have.

For most people, letting the launcher handle Proton is the easiest choice.

![Proton setup](images/03-proton-menu.png)

After clicking Continue, move on to choosing where the Proton prefix should be created.

</details>

<details>
<summary><strong>Wine</strong></summary>

Select the Wine installation you want the launcher to use.

The launcher will show whether Wine and Winetricks were detected. If either one is missing, install it first and then return to the launcher.

![Wine setup](images/04-wine-menu.png)

After clicking Continue, move on to choosing where the Wine prefix should be created.

</details>

## 4. Choose where to create the Wine prefix

Choose where the launcher should create the Wine or Proton prefix. This is where Alicia's Windows environment and settings will be stored.

The default location is recommended. If you choose another folder, make sure your user account can write to it.

![Prefix location](images/05-prefix-setup.png)

## 5. Choose where Alicia should be installed

Choose where you want the game files to be stored.

The default location is fine for most people. If you choose another drive or folder, make sure your user account can write to it.

![Game installation path](images/06-game-install.png)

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

Once setup is complete, you will reach the main launcher screen. Here you just press **Enter the playtest**.

![Launcher ready](images/09-ready.png)

If something goes wrong after setup, see [[Linux Troubleshooting]].
