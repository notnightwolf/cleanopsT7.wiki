**Answers to common questions about Clean Ops, the patch for Call of Duty: Black Ops III.**

***

## 1. Why does my antivirus flag Clean Ops as a threat?

It's a **false positive**. The `d3d11.dll` is packed to protect the code from misuse. Real malware does that too, so some antivirus programs are cautious.

**What you can do:**

1.  **Check the source:** only download Clean Ops from [cleanops.dev](https://cleanops.dev) or our [GitHub page](https://github.com/notnightwolf/cleanopsT7).
2.  **Add an exclusion** for the file in your antivirus (Windows Defender, Bitdefender, Malwarebytes, Avast and so on). Usually it's here: `C:\Program Files (x86)\Steam\steamapps\common\Call of Duty Black Ops III\d3d11.dll`
3.  **Check the quarantine:** if the file disappeared, restore it there and mark it as safe.
4.  **Wait:** after an update it can take a few days until Windows Defender knows the new file.

## 2. How do I open or close the Clean Ops menu?

Press **`Insert`** on your keyboard. With a controller, press and hold the **right stick**.

The menu also opens by itself when the game starts. You can turn that off under [Settings > System](https://github.com/notnightwolf/cleanopsT7/wiki/Full-Explanation-of-the-Ingame-User-Interface#system).

**If nothing happens:**

1.  **Is Clean Ops loaded?** Look for the text "Clean Ops T7" at the top right of the main menu. If it's missing, see [FAQ 9](https://github.com/notnightwolf/cleanopsT7/wiki/Frequently-Asked-Questions#9-clean-ops-doesnt-load--the-menu-doesnt-appear--no-clean-ops-t7-text).
2.  **No `Insert` key?** On small keyboards it's often `Fn` plus another key, check the manual of your keyboard. Or choose another key, see [FAQ 8](https://github.com/notnightwolf/cleanopsT7/wiki/Frequently-Asked-Questions#8-how-do-i-change-the-hotkey-for-the-menu).

## 3. How do I report a cheater?

Report them in the Clean Ops menu **while you are in the same match**:

1.  Open the menu (`Insert`) and go to the **Players** tab.
2.  Click the player.
3.  Choose one or more reasons: Aimbot, Wallhack, Exploiting or Godmode.
4.  Click **SEND REPORT**.

This works in public Multiplayer matches. More: [Reporting a Player](https://github.com/notnightwolf/cleanopsT7/wiki/Full-Explanation-of-the-Ingame-User-Interface#reporting-a-player)

**Why in the game?** The report contains the Steam ID of the player and details of the match. That way our team looks at the right player.

**Do you have a video?** You can also create a **Report Ticket** in the #support channel on our [Discord Server](https://discord.gg/3hR2ffzhfV) and add the link or the file. The report in the game is still needed.

**Please note:** report cheating only, not insults, camping or weapons. One report per player is enough.

## 4. What is Clean Ops' policy on modded classes, glitches, and toxic behavior?

We want to stop cheating, not tell people how to play.

**You get banned for:**

*   Cheat software (aimbot, wallhack, spinbot, no recoil and so on).
*   Game-breaking exploits like god mode classes.
*   Crashing matches or kicking other players with exploits on purpose.
*   Getting around a ban, for example with another account or by letting a banned player use your account or your game.

**You don't get banned for:**

*   **Modded classes (Pick-10 glitch):** more than 10 items in a class. The glitch has been in the game since launch and was never fixed.
*   **Toxic behavior:** trash talk, insults, camping or "annoying" weapons (Brecci, Olympia, P-06 and so on).

If somebody annoys you, mute them in the game or find another match in the [Sessions tab](https://github.com/notnightwolf/cleanopsT7/wiki/Full-Explanation-of-the-Ingame-User-Interface#sessions).

The full rules are in our [Terms of Service](https://cleanops.dev/documents/tos.html).

## 5. Why does my game crash?

Try these steps in this order:

1.  **Remove other patches and tools.** Clean Ops doesn't work together with t7patch, MXT and similar tools, see [FAQ 14](https://github.com/notnightwolf/cleanopsT7/wiki/Frequently-Asked-Questions#14-is-clean-ops-compatible-with-other-modstools-mxt-t7patch).
2.  **Restart your PC.**
3.  **Reset the settings.** Close the game, open the `cleanops` folder in your game folder and delete `config.json`. Clean Ops creates a new one.
4.  **Turn off Discord Rich Presence** under [Settings > Discord](https://github.com/notnightwolf/cleanopsT7/wiki/Full-Explanation-of-the-Ingame-User-Interface#discord). If the game crashes before you can open the menu, close it and replace `config.json` with [this one](https://github.com/notnightwolf/cleanopsT7/blob/main/FAQ/config.json). It also resets your other settings.
5.  **Turn off overlays,** for example the Discord overlay.
6.  **Check the game files.** In Steam, right-click the game > Properties > Installed Files > Verify integrity of game files.

**Does it still crash?** Look into the `cleanops\logs` folder. Create a ticket in the #support channel on our [Discord Server](https://discord.gg/3hR2ffzhfV) and add the newest `crash_*.txt` and `log_*.txt`.

## 6. What can I do if I get an error at the start and the game closes?

It depends on the message:

**"Clean Ops was unable to read your SteamID64"**

1.  Close programs that change Steam or add something to it, then try again.
2.  Restart Steam, or your PC.

**"Could not establish a secure connection to the Clean Ops Backend"**

1.  If the message tells you to restart Steam: right-click the Steam icon in the tray, choose Exit, then start Steam again.
2.  Check your internet connection. A firewall or a VPN can block the connection too.
3.  Check the announcements on our [Discord Server](https://discord.gg/3hR2ffzhfV). Our server may be down.

**"Version Mismatch Detected"**

1.  Let Clean Ops check for an update.
2.  Clean Ops needs the latest Steam version of Black Ops III. Check your game files: right-click the game in Steam > Properties > Installed Files > Verify integrity of game files.

**"Could not reach cleanops.dev to check for updates"**

Clean Ops skips the update and the game starts with the version you have.

**"This account is blacklisted from Clean Ops"**

See [FAQ 15](https://github.com/notnightwolf/cleanopsT7/wiki/Frequently-Asked-Questions#15-how-do-i-appeal-a-ban--why-was-i-banned).

## 7. Why am I getting kicked / disconnected from servers?

1.  **DLC Ownership is on:** official servers that play DLC maps kick you. Turn it off under [Tools > Spoofing](https://github.com/notnightwolf/cleanopsT7/wiki/Full-Explanation-of-the-Ingame-User-Interface#spoofing).
2.  **Another player kicked you:** cheaters can use exploits to kick others. Clean Ops blocks many of them, but not those that work on the server itself. Join another session.
3.  **The server crashed:** then everybody is disconnected. That can be a problem of the server, or a cheater crashed it.
4.  **The host left:** in a P2P lobby the match ends when the host closes the game or loses the connection.
5.  **Steam has a problem or maintenance:** wait a few minutes and try again.
6.  **The playlists were updated:** the game says that the game settings have changed. Restart the game.
7.  **Clean Ops lost its connection:** public Multiplayer is locked after a few minutes without a connection. The light at the bottom right of the menu shows the status.

If you think that Clean Ops kicked you by mistake, create a ticket on our [Discord Server](https://discord.gg/3hR2ffzhfV).

## 8. How do I change the hotkey for the menu?

**In the menu:**

1.  Open the menu and go to [Settings > System](https://github.com/notnightwolf/cleanopsT7/wiki/Full-Explanation-of-the-Ingame-User-Interface#system).
2.  Click the key next to **Menu Hotkey**.
3.  Press the new key.

**If you can't open the menu:**

1.  Close the game.
2.  Open the `cleanops` folder in your game folder, then open `config.json` with a text editor.
3.  Find `"menu_hotkey": 45`. The number is the code of the key, 45 is `Insert`.
4.  Change the number, for example to 112 for `F1`, 121 for `F10` or 36 for `Home`. Save the file and start the game.

[Microsoft's list](https://learn.microsoft.com/en-us/windows/win32/inputdev/virtual-key-codes) has the codes of all keys. They are hexadecimal there, so convert them first: `0x70` is 112.

## 9. Clean Ops doesn't load / The menu doesn't appear / No "Clean Ops T7" text

If the text "Clean Ops T7" is missing at the top right of the main menu, the game didn't load the `d3d11.dll`.

1.  **Is the file in the right place?** The `d3d11.dll` must be in the game folder, next to `BlackOps3.exe`. In Steam: right-click the game > Manage > Browse local files.
2.  **Did your antivirus delete it?** Check the quarantine, see [FAQ 1](https://github.com/notnightwolf/cleanopsT7/wiki/Frequently-Asked-Questions#1-why-does-my-antivirus-flag-clean-ops-as-a-threat).
3.  **Is it named exactly `d3d11.dll`?** If you downloaded it more than once, your browser may have named it `d3d11 (1).dll`.
4.  **Did you hold `Shift` at the start?** That starts the game without Clean Ops.
5.  **Do you use Linux?** Set the launch options in Steam to `WINEDLLOVERRIDES="d3d11=n,b" %command%`

If the text is there but the menu doesn't open, see [FAQ 2](https://github.com/notnightwolf/cleanopsT7/wiki/Frequently-Asked-Questions#2-how-do-i-open-or-close-the-clean-ops-menu).

## 10. Clean Ops causes FPS drops or stuttering

Clean Ops fixes FPS drops that the game itself causes by constantly checking your DLCs. If the game runs worse with it:

1.  **Compare:** hold `Shift` at the start to play without Clean Ops once. If it stutters there too, Clean Ops isn't the reason. Don't play online like that, you aren't protected.
2.  **Check your CPU:** Black Ops III needs a lot of CPU power. If it's always close to 100 % in the Task Manager, lower the graphics settings and close other programs.
3.  **Try V-Sync and frame limiters:** turn V-Sync off, or set the limit slightly below the refresh rate of your monitor.

If it's only worse with Clean Ops, create a ticket on our [Discord Server](https://discord.gg/3hR2ffzhfV). Tell us your PC specs and when it stutters.

## 11. How does Clean Ops remove cheaters? / How is this different from t7patch?

**Clean Ops has a list of confirmed cheaters:**

1.  Players report cheaters in the game, see [FAQ 3](https://github.com/notnightwolf/cleanopsT7/wiki/Frequently-Asked-Questions#3-how-do-i-report-a-cheater).
2.  Our moderators review the reports. Only a moderator puts somebody on the list. Modded stats, levels or classes alone are not a reason.
3.  If a player on the list is in your public match, Clean Ops removes them. It doesn't matter whether they use Clean Ops themselves.

You see it as a toast notification and in the [Logs](https://github.com/notnightwolf/cleanopsT7/wiki/Full-Explanation-of-the-Ingame-User-Interface#logs) tab.

**Difference to the t7patch by serious:** the t7patch fixes security problems and bugs. Clean Ops includes these fixes and adds the cheater removal, P2P hosting, the session browser, reports and more. It replaces the t7patch, so don't use both.

## 12. Why can my friends not join me?

1.  **Check the Connectivity Filter** under [Settings > Security](https://github.com/notnightwolf/cleanopsT7/wiki/Full-Explanation-of-the-Ingame-User-Interface#security). With **Block all** nobody can join you. **Friends** only lets your Steam friends in.
2.  **Look for a join request.** Clean Ops asks you before strangers join, or before anybody joins if you set it that way. Press `F7` to accept or `F8` to decline.
3.  **Check the Network Password** under Settings > Security. If one of you uses a password, all of you need the same one.
4.  **Turn on Open NAT Type** under [Tools > Spoofing](https://github.com/notnightwolf/cleanopsT7/wiki/Full-Explanation-of-the-Ingame-User-Interface#spoofing). If that doesn't help, forward the ports of the game on your router. They are on the [Activision Support page](https://support.activision.com/uk/en/articles/ports-used-for-call-of-duty-games).
5.  **Check your friend's game:** everybody should have the latest version of Clean Ops.

IP Spoofing is not the reason: parties and invites work with it.

## 13. Does Clean Ops unlock items / camos / levels?

**Only Black Market content, and only while Clean Ops is running.** Turn on **Black Market** under [Tools > Spoofing](https://github.com/notnightwolf/cleanopsT7/wiki/Full-Explanation-of-the-Ingame-User-Interface#spoofing) to use DLC weapons, camos, outfits and Mega GobbleGums you don't own. We added it so that nobody needs cheat software for that.

There is no "Unlock All" for levels, normal weapons or camos, and we don't plan one.

Don't use tools like MXT to unlock things. They can crash the game together with Clean Ops, and players who also used their cheats were banned, even if it was only for a moment.

## 14. Is Clean Ops compatible with other mods/tools (MXT, t7patch)?

*   **t7patch by serious:** no. Clean Ops already includes its fixes, and both change the same parts of the game.
*   **Cheat menus (MXT and so on):** no. They crash the game, and cheating **gets you banned**.
*   **Zombies mods from the Workshop:** it depends on the mod. Big mods that change a lot of the game, like All-around Enhancement, can cause problems.

If something doesn't work, try it with Clean Ops alone first.

## 15. How do I appeal a ban? / Why was I banned?

If the game says **"This account is blacklisted from Clean Ops"** and closes, our moderators have put your account on the list of cheaters. The reasons are in [FAQ 4](https://github.com/notnightwolf/cleanopsT7/wiki/Frequently-Asked-Questions#4-what-is-clean-ops-policy-on-modded-classes-glitches-and-toxic-behavior).

**What a ban means:** you can't use Clean Ops, and you are removed from public matches with Clean Ops users. It doesn't affect your Steam account or matches without Clean Ops users.

**If you think it's a mistake:**

1.  Go to the #support channel on our [Discord Server](https://discord.gg/3hR2ffzhfV) and create a ticket.
2.  Select **"Appeal a Ban"**.
3.  Add the link to your Steam profile or your SteamID64.
4.  Explain politely why you think the ban is wrong. A moderator will look at it.

Threats and insults end the appeal.

***

_If your issue is not covered here, look through the [wiki](https://github.com/notnightwolf/cleanopsT7/wiki), ask in the #support-public channel or create a ticket in the #support channel on our [Discord Server](https://discord.gg/3hR2ffzhfV)._
