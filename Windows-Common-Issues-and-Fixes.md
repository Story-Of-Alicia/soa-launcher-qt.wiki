## Launcher is stuck on "waiting for browser authentication"

### Old installation is present
The link can mistakenly be sent first to the bridge.exe if the old setup is present on the device. Delete the old setup, download it anew via the launcher, then attempt authentication again.

### Browser issues
The browser used can potentially block the link from being used correctly. Use a different browser like [FireFox](https://www.firefox.com/en-US/) or [LibreWolf](https://librewolf.net/).

You can open the authentication page manually by copying this link and pasting it in the search bar: [Link](https://discord.com/oauth2/authorize?client_id=1272602862043795586&response_type=code&redirect_uri=https%3A%2F%2Fauthentication.storyofalicia.com%2F&scope=identify)

## Launcher does not show up or shows up white
1. Press WIN + R then type in **regedit**. On top change the address to `\HKEY_LOCAL_MACHINE\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall\Microsoft EdgeWebView`
2. There will be something called **SystemComponent**. Right-click it ➙ Modify ➙ change the value to Hexadecimal 0
3. Afterwards, open the Control Panel and in the search tab type ''change or remove''. An option will show up under **Programs and Features**.
4. Then, scroll down until you find **Microsoft Edge WebView2 Runtime**.
5. When found: right-click it ➙ Change ➙ and then the **Repair** option will show up; select it.
6. Once the repair is complete, restart the device.

After that the launcher should show up as intended.