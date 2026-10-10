This page covers common problems with the Story of Alicia Launcher and Alicia on Windows, and how to fix them.

Find the problem you're having and follow the steps. If nothing works, ask in the [Story of Alicia Discord](https://discord.gg/storyofalicia). You don't need to start changing random Windows settings.

## Before you start

Try these first. Sometimes that's all you need.

1. Restart your computer.
2. Check for Windows updates and install any that are pending.
3. Check that your graphics drivers are up to date. For AMD, use [AMD Software](https://www.amd.com/en/support/download/drivers.html). For NVIDIA, use the [NVIDIA app](https://www.nvidia.com/en-us/software/nvidia-app/).
4. Try the launcher again. If it still fails, remember the exact error message.

**Windows on ARM:** If your computer uses a Snapdragon or another ARM processor, you may run into more graphical issues and crashes. Some of these compatibility problems don't have a fix yet.

## Launcher problems

### Stuck on "Waiting for browser authentication"

This means the launcher is still waiting for your browser to send your login back.

1. If you played Alicia before the current launcher was introduced, check if you still have the old installation with `bridge.exe`. That old setup can open instead of the new launcher. Remove it if you no longer need it, then try signing in again.
2. Try another browser, like Firefox or LibreWolf.
3. If the login page won't open, [open the Discord authentication page manually](https://discord.com/oauth2/authorize?client_id=1272602862043795586&response_type=code&redirect_uri=https%3A%2F%2Fauthentication.storyofalicia.com%2F&scope=identify).
4. After signing in, allow the browser to open the Story of Alicia Launcher when it asks.

Don't share login links containing your personal authentication code or token.

### Launcher is white, blank, or doesn't appear

This is often related to **Microsoft Edge WebView2 Runtime**, which the Windows launcher uses to display its interface.

1. Close the launcher.
2. Open **Control Panel → Programs → Programs and Features**.
3. Find **Microsoft Edge WebView2 Runtime**.
4. Right click it, select **Change**, then **Repair** if those options are available.
5. Restart your computer and try opening the launcher again.

If WebView2 is missing or you can't repair it, download it from [Microsoft's WebView2 page](https://developer.microsoft.com/en-us/microsoft-edge/webview2/).

<details>
<summary><strong>WebView2 doesn't show a Repair option</strong></summary>

There is also a registry workaround that can make the Repair option appear. **Be careful with Registry Editor. Changing the wrong thing can break Windows settings.** If you're not comfortable with it, ask someone in the Discord to help.

1. Open **Registry Editor** as administrator.
2. Go to:

   ```text
   HKEY_LOCAL_MACHINE\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall\Microsoft EdgeWebView
   ```

3. Back up the registry key using **File → Export**.
4. Find `SystemComponent` and change its hexadecimal value to `0`.
5. Go back to **Programs and Features**, find Microsoft Edge WebView2 Runtime, then choose **Change → Repair**.
6. Restart your computer.

If the key or value isn't there, don't create it yourself. Ask for help instead.

</details>

### Launcher fails to download the game

First, open **Show Log** from the launcher menu. You can also find launcher logs here:

```text
%appdata%\Story of Alicia Launcher
```

**Error: Alicia 1.0 and 2.0 need separate installation folders**

Alicia 1.0 and 2.0 cannot share the same folder. One installation also cannot be inside the other's folder.

1. Open the game installation location setting in the launcher.
2. Pick a separate folder for each version.
3. Try installing the game again.

**Error: `Could not hash file ... .download`**

This means the launcher couldn't verify one of the downloaded files.

1. Close and reopen the launcher, then try the download again.
2. Open **Windows Security → Virus & threat protection → Protection history** and check if anything was blocked or quarantined.
3. If your antivirus is interfering, make sure the game came from an official source before asking a helper if an exception is appropriate.

If your antivirus is confirmed to be blocking the game files, adding an exclusion for the **game folder** may help. Don't exclude your entire Downloads folder or disable antivirus protection just to install the game.

If it still fails, send the exact error and the launcher log in the Discord.

## Game problems

### Alicia closes immediately or keeps crashing

Check the launcher log for something like this:

```text
tracked game process exited ... exit code: C0000005
```

The exit code tells us a little more about what happened. Here are the ones we currently know about.

**`C0000005`: Access violation**

If DXVK is enabled in the launcher, try disabling it and launching again. If it still crashes, try the basic checks at the top of this page. We may need a crash dump if nothing helps.

**`C0000409`: Stack buffer overrun or fail fast**

This can also happen with DXVK enabled. Turn DXVK off and try again. If that doesn't help, go through the basic checks. A crash dump may be needed.

**`C80000C8`: Logic error**

If you get this code, ask a helper about collecting a crash dump with ProcDump.

**`FFFFFFFF`: Unknown error**

Restart your computer, check Windows and your graphics drivers for updates, then try again. If it still doesn't work, a complete reinstall with Geek Uninstaller or a ProcDump crash dump may help.

The ProcDump instructions are further down this page. You don't need to use it unless the usual fixes haven't worked or a helper asks for it.

### Error 23: Data error (CRC-check)

You might see this in the launcher log:

```text
Data error (CRC-check) (os error 23)
```

This usually means Windows couldn't read or verify some data. The game files might be corrupted, or there could be an issue with the drive itself.

1. Try **Repair files** in the launcher if that option is available.
2. If repair doesn't fix it, remove the game installation and download it again. See **Geek Uninstaller** below if you need a complete reinstall.
3. If other programs or files on the same drive are also giving CRC errors, check the drive's health instead of reinstalling Alicia over and over.

A full reinstall can remove your settings and downloaded game files. Also, one CRC error doesn't automatically mean your drive needs replacing. Ask for help before assuming that.

### Error 4551: An Application Control policy has blocked this file

The launcher log may show:

```text
An Application Control policy has blocked this file. (os error 4551)
```

Windows or security software is stopping a file from running.

1. Open **Windows Security → Virus & threat protection → Protection history**.
2. Check if Alicia or the launcher has been blocked.
3. If you use another antivirus, such as McAfee, Kaspersky, or Bitdefender, check its blocked files or quarantine list too.
4. If you can't tell what blocked it, share the details with a helper.

If antivirus is confirmed to be blocking the game by mistake, you can check **Virus & threat protection → Manage settings → Exclusions → Add or remove exclusions**. Choose **Add an exclusion → Folder** and select the Alicia game folder.

**Only do this if you've verified that the game files are trustworthy.** An Application Control policy isn't always an antivirus detection, so adding an exclusion won't necessarily fix error 4551.

If you're using a school or work computer, the administrator may need to approve the game.

### Game models or textures look warped

If horses, characters, or other models look stretched or distorted, try DXVK.

1. Open the launcher settings and enable **DXVK** if it's off.
2. Launch Alicia again and see if the graphics look normal.
3. If Alicia starts crashing with DXVK enabled, turn it back off.

We've seen this more often with Intel graphics and Windows on ARM devices. Unfortunately, some computers might not have a working fix for it yet.

### Missing `d3dx9_42.dll`

If Alicia says it can't find `d3dx9_42.dll`, try a repair first.

1. Close Alicia.
2. Use **Repair files** in the launcher if it's available.
3. Start the game again.

<details>
<summary><strong>If repairing doesn't fix the missing DLL</strong></summary>

There is another workaround you can try. Please don't download DLL files from random websites.

1. Open File Explorer and go to `C:\Windows\SysWOW64`.
2. Find `d3d9.dll` and copy it. **Don't move or rename the original file.**
3. Paste the copy into Alicia's game installation folder.
4. Start the game through the launcher. It should detect the unexpected files and offer a repair. This repair can recreate `d3dx9_31.dll` and `d3dx9_42.dll`, with the old files kept as `.bak` backups.
5. Complete the repair and try launching Alicia again.

If the repair complains that `d3dx9_42.dll.bak` is being used by another process (**OS error 32**), close Alicia and anything else using the game files. A leftover `.bak` file may need to be removed, but ask a helper first if you're unsure which file it is.

</details>

## Tools for difficult problems

Most people won't need these. They're mainly for when the fixes above don't work or a helper asks you to collect more information.

<details>
<summary><strong>ProcDump: Collect a crash dump</strong></summary>

[ProcDump](https://learn.microsoft.com/en-us/sysinternals/downloads/procdump) is a Microsoft tool that can save information about a game crash. It helps us figure out what actually happened.

1. Download ProcDump from Microsoft and extract the ZIP. You don't need to open the files inside yet.
2. Create a folder named `C:\Dumps`.
3. Open **Command Prompt** and go to the folder containing `procdump64.exe`. For example:

   ```bat
   cd "%USERPROFILE%\Downloads\ProcDump"
   ```

4. Type this command, but don't run it yet:

   ```bat
   procdump64.exe -ma -e 1 -f C0000005 Alicia.exe C:\Dumps
   ```

5. Open the launcher and start Alicia. When Alicia is running, press **Enter** in Command Prompt. If the game closes too quickly, ask a helper about other ProcDump options.
6. Accept the license prompt if it appears. ProcDump will watch for the selected exception and save a `.dmp` file in `C:\Dumps` if it catches one.

This command is for `C0000005`. Different errors may need a different command, so ask a helper if yours doesn't match.

Crash dumps can be very large and can contain private information from your computer's memory. **Don't post them publicly.** Only send them to trusted support staff when they're requested.

</details>

<details>
<summary><strong>Geek Uninstaller: Completely reinstall Alicia</strong></summary>

[Geek Uninstaller](https://geekuninstaller.com/download) can remove the launcher and leftover files if a normal reinstall isn't enough.

1. Download Geek Uninstaller and extract it if you downloaded the ZIP.
2. Open the program and find **Story of Alicia Launcher** in the list.
3. Select **Uninstall** and go through the steps.
4. When Geek Uninstaller offers to remove leftover files, review the list before allowing it to delete anything.
5. Reinstall the Story of Alicia Launcher and download Alicia again if needed.

**Be careful:** Removing leftover files may also remove launcher settings and downloaded game files. This should be a last resort.

</details>

## Still need help?

Join the [Story of Alicia Discord](https://discord.gg/storyofalicia) and ask in **#helper-chat**.

Tell us what happened, what you've already tried, and the exact error code if you have one. Include the launcher log from **Show Log** if possible. Check it for private information before sending it.

## Credits

Windows troubleshooting guide created by **Katsu** and edited by **Venndia**.
