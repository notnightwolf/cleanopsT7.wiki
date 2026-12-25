**Answers to common questions about Clean Ops, the patch for Call of Duty: Black Ops III.**

***

## 1. Why does my antivirus flag Clean Ops as a threat?

It's a **false positive**. The `d3d11.dll` is packed to protect the code from misuse. Real malware does that too, so some antivirus programs are cautious.

**What you can do:**

1.  **Check the source:** only download Clean Ops from [cleanops.dev](https://cleanops.dev) or our [GitHub page](https://github.com/notnightwolf/cleanopsT7).
2.  **Add an exclusion** for the file in your antivirus (Windows Defender, Bitdefender, Malwarebytes, Avast and so on). Usually it's here: `C:\Program Files (x86)\Steam\steamapps\common\Call of Duty Black Ops III\d3d11.dll`
3.  **Check the quarantine:** if the file disappeared, restore it there and mark it as safe.
4.  **Wait:** after an update it can take a few days until Windows Defender knows the new file.

**Your browser blocks the download?** That has the same reason. Open the downloads list of your browser and choose to keep the file. An ad blocker can stop the download too. Then check the size of the file: if it has 0 KB or is much smaller than on the website, it isn't complete. Download it again, or use another browser.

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

**Please note:** report cheating only, not insults, camping or weapons. One report per player, per match is enough.

## 4. What is Clean Ops' policy on modded classes, glitches, and toxic behavior?

We want to stop cheating, not tell people how to play.

**You get banned for:**

*   Cheat software (aimbot, wallhack, spinbot, no recoil and so on).
*   Game-breaking exploits like god mode classes.
*   Crashing matches or kicking other players with exploits on purpose.
*   Getting around a ban, for example with another account or by letting a banned player use your account or your game.

**You don't get banned for:**

*   **Modded classes (Pick-10 glitch):** more than 10 items in a class. The glitch has been in the game since launch and was never fixed. We don't support or condone it, but it's not a reason for a ban.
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

**The screen stays black at the start?** Wait a few minutes first, on slow PCs it can take long. Then hold `Shift` at the start to run the game without Clean Ops. If it stays black there too, it's a problem of the game or your PC.

**Does it still crash?** Look into the `cleanops\logs` folder. Create a ticket in the #support channel on our [Discord Server](https://discord.gg/3hR2ffzhfV) and add the newest `crash_*.txt` and `log_*.txt`.

## 6. What can I do if I get an error at the start and the game closes?

It depends on the message:

**"Could not establish a secure connection to the Clean Ops Backend"**

1.  **Does the message tell you to restart Steam?** Then right-click the Steam icon in the tray, choose Exit, and start Steam again. If it doesn't, go on with the next step.
2.  **Open [cleanops.dev](https://cleanops.dev) in your browser.** If it doesn't load, something blocks the connection. Change the DNS server of your PC to `1.1.1.1` (Cloudflare) or `8.8.8.8` (Google). If that doesn't help, your internet provider may block it. Try a VPN.
3.  **Check your antivirus and firewall.** Malwarebytes and others can block the connection. Allow `cleanops.dev` and `dynamic.cleanops.dev`.
4.  **Do you use a VPN?** Turn it off or choose another location.
5.  **Check the announcements** on our [Discord Server](https://discord.gg/3hR2ffzhfV). Our server may be down.

**"Version Mismatch Detected"**

1.  **Get the latest version of the game.** Delete `BlackOps3.exe` in the game folder. Then right-click the game in Steam > Properties > Installed Files > Verify integrity of game files. Steam downloads the current file. Without deleting it first, this often doesn't help.
2.  **Get the latest version of Clean Ops.** Download the `d3d11.dll` from [cleanops.dev](https://cleanops.dev) and replace the old one in the game folder.
3.  **Did Black Ops III just get an update?** Then Clean Ops needs one too. Check the announcements on our [Discord Server](https://discord.gg/3hR2ffzhfV).

**"Version Mismatch Detected" in another game or program**

There is a `d3d11.dll` from Clean Ops in the folder of that program, often in your Downloads folder. Delete it there. It belongs only in the Black Ops III folder.

**"Clean Ops was unable to read your SteamID64"**

Restart Steam, or your PC. Close programs that change Steam or add something to it.

**"Could not reach cleanops.dev to check for updates"**

Clean Ops skips the update and the game starts with the version you have. If it happens every time, try the steps for the secure connection above.

**"This account is blacklisted from Clean Ops"**

See [FAQ 15](https://github.com/notnightwolf/cleanopsT7/wiki/Frequently-Asked-Questions#15-how-do-i-appeal-a-ban--why-was-i-banned).

## 7. Why am I getting kicked / disconnected from servers?

1.  **DLC Ownership is on:** official servers that play DLC maps kick you. Turn it off under [Tools > Spoofing](https://github.com/notnightwolf/cleanopsT7/wiki/Full-Explanation-of-the-Ingame-User-Interface#spoofing).
2.  **Another player kicked you:** cheaters can use exploits to kick others. Clean Ops blocks many of them, but not those that work on the server itself. Join another session.
3.  **The server crashed:** then everybody is disconnected. That can be a problem of the server, or a cheater crashed it. When it happens a lot, play in P2P lobbies: they are much harder to crash.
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

1.  **Is it named exactly `d3d11.dll`?** This is the most common reason. If you downloaded it more than once, your browser named it `d3d11 (1).dll`. Delete the old file and rename the new one.
2.  **Is the file in the right place?** It must be in the game folder, next to `BlackOps3.exe`. In Steam: right-click the game > Manage > Browse local files.
3.  **Is the file complete?** If it has 0 KB, your browser or antivirus stopped the download. Download it again, see [FAQ 1](https://github.com/notnightwolf/cleanopsT7/wiki/Frequently-Asked-Questions#1-why-does-my-antivirus-flag-clean-ops-as-a-threat).
4.  **Did your antivirus delete it?** Restore it from the quarantine and add an exclusion.
5.  **Did you hold `Shift` at the start?** That starts the game without Clean Ops.
6.  **Do you use Linux or a Steam Deck?** Set the launch options in Steam to `WINEDLLOVERRIDES="d3d11=n,b" %command%`

**The game doesn't start at all?** Check points 3 and 4 first. On Windows, remove the launch options for Linux, the game doesn't start with them.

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

You see it as a toast notification and in the [Logs](https://github.com/notnightwolf/cleanopsT7/wiki/Full-Explanation-of-the-Ingame-User-Interface#logs) tab. **"Ban issued"** with a Steam ID means that somebody was just put on the list. Every player sees it, it's not about you.

**Difference to the t7patch by serious:** the t7patch fixes security problems and bugs. Clean Ops includes these fixes and adds the cheater removal, P2P hosting, the session browser, reports and more. It replaces the t7patch, so don't use both.

## 12. Why can my friends not join me?

**Settings in Clean Ops:**

1.  **Connectivity Filter** under [Settings > Security](https://github.com/notnightwolf/cleanopsT7/wiki/Full-Explanation-of-the-Ingame-User-Interface#security): with **Block all** nobody can join you. **Friends** only lets your Steam friends in.
2.  **Join request:** Clean Ops asks you before strangers join, or before anybody joins if you set it that way. Press `F7` to accept or `F8` to decline.
3.  **Network Password** under Settings > Security: if one of you uses a password, all of you need the same one.

**Settings in the game:**

4.  **Party Privacy:** open **Social** at the bottom right of the game's menu and check the party settings.
5.  **Same version:** everybody needs the latest version of the game and of Clean Ops.
6.  **Try it from the main menu.** Restart the game on both sides and join there. Try it through Steam and through the friends list in the game.

**Your networks:**

7.  **NAT type:** if one of you has Strict or Moderate, the connection can fail. **Open NAT Type** under [Tools > Spoofing](https://github.com/notnightwolf/cleanopsT7/wiki/Full-Explanation-of-the-Ingame-User-Interface#spoofing) helps when the game refuses because of it, but it doesn't change your network. To really fix it, turn on UPnP in your router or forward the ports of the game. They are on the [Activision Support page](https://support.activision.com/uk/en/articles/ports-used-for-call-of-duty-games).
8.  **VPN:** if one of you uses a VPN, try it without or with another location. If nobody does, a VPN can help.

IP Spoofing is not the reason: parties and invites work with it.

## 13. Does Clean Ops unlock items / camos / levels?

**Only Black Market content, and only while Clean Ops is running.** Turn on **Black Market** under [Tools > Spoofing](https://github.com/notnightwolf/cleanopsT7/wiki/Full-Explanation-of-the-Ingame-User-Interface#spoofing) to use DLC weapons, camos, outfits and Mega GobbleGums you don't own. We added it so that nobody needs cheat software for that.

*   Nothing is unlocked for good. When you turn it off, the items are locked again, and classes that use them can be reset.
*   Supply drops can't be opened while it's on. You don't need them, everything in them is already unlocked.

There is no "Unlock All" for levels, normal weapons or camos, and we don't plan one.

Don't use tools like MXT to unlock things. They can crash the game together with Clean Ops, and players who also used their cheats were banned, even if it was only for a moment.

## 14. Is Clean Ops compatible with other mods/tools (MXT, t7patch)?

*   **t7patch by serious:** no. Clean Ops already includes its fixes, and both change the same parts of the game.
*   **Cheat menus (MXT and so on):** no. They crash the game, and cheating **gets you banned**.
*   **Zombies mods from the Workshop:** it depends on the mod. Big mods that change a lot of the game, like All-around Enhancement, can cause problems.

*   **Other clients (BOIII, T7x and so on):** no. Clean Ops only works with the current Steam version of the game, not with older versions, the Microsoft Store or other clients.

If a mod doesn't work, try it with Clean Ops alone first. To play a mod without Clean Ops, hold `Shift` while the game starts. Don't play online like that, you aren't protected.

## 15. How do I appeal a ban? / Why was I banned?

If the game says **"This account is blacklisted from Clean Ops"** and closes, our moderators have put your account on the list of cheaters. The reasons are in [FAQ 4](https://github.com/notnightwolf/cleanopsT7/wiki/Frequently-Asked-Questions#4-what-is-clean-ops-policy-on-modded-classes-glitches-and-toxic-behavior).

**What a ban means:** you can't use Clean Ops, and you are removed from public matches with Clean Ops users. It doesn't affect your Steam account or matches without Clean Ops users.

**You never used Clean Ops?** You can still be on the list. Clean Ops users report cheaters they meet in public matches, and the cheater doesn't need Clean Ops for that. The ban stays with the Steam account, also if somebody else played on it.

**If you think it's a mistake:**

1.  Go to the #support channel on our [Discord Server](https://discord.gg/3hR2ffzhfV) and create a ticket.
2.  Select **"Appeal a Ban"**.
3.  Add the link to your Steam profile or your SteamID64.
4.  Explain politely why you think the ban is wrong. A moderator will look at it.

Threats and insults end the appeal.

## 16. "The remote host is unreachable" / I can't join a session

Your PC and the PC of the host can't connect to each other. The reason can be on your side or on the side of the host, so it can work with one lobby and fail with another.

1.  **Try another session,** or an official server.
2.  **Do you use a VPN?** Turn it off or choose another location. Some VPNs block these connections.
3.  **You don't use a VPN?** Try one. It can help if your network is too strict.
4.  **Open your network:** turn on UPnP in your router or forward the ports of the game, see [FAQ 12](https://github.com/notnightwolf/cleanopsT7/wiki/Frequently-Asked-Questions#12-why-can-my-friends-not-join-me).
5.  **Check your firewall:** allow Black Ops III.
6.  **Host a lobby yourself:** see [P2P Hosting](https://github.com/notnightwolf/cleanopsT7/wiki/Full-Explanation-of-the-Ingame-User-Interface#p2p-hosting).

## 17. How do I play Zombies with friends? / Can I host Zombies?

You don't need the P2P hosting of Clean Ops for that. It's for Multiplayer only, because Zombies matches always run on the PC of a player.

*   **Only with friends:** start a private game in Zombies and invite them, in the game or through Steam.
*   **With other players:** search for a public match. If you are the first one in the lobby, you are the host.
*   **Workshop maps:** everybody needs the map installed before you start.

Clean Ops protects you in Zombies too, you don't have to turn anything on. If your friends can't join, see [FAQ 12](https://github.com/notnightwolf/cleanopsT7/wiki/Frequently-Asked-Questions#12-why-can-my-friends-not-join-me).

## 18. Why are there so few sessions? / Why does nobody join my P2P lobby?

**Few sessions:** Clean Ops shows the servers of the game, we don't run any ourselves. Sometimes many official servers are offline or get crashed. Turn off **Hide empty** in the [Sessions tab](https://github.com/notnightwolf/cleanopsT7/wiki/Full-Explanation-of-the-Ingame-User-Interface#sessions) to see the empty ones too, or host a lobby.

**Nobody joins your lobby:**

1.  **Give it some time.** It can take a few minutes until others find it. It works best in the evening, when most people play.
2.  **Choose a popular mode like Team Deathmatch and leave DLC maps off.** Hardcore modes and lobbies with DLC maps rarely fill.
3.  **Set the players needed to start to 2.** You can play while others join.
4.  **Do you use a VPN?** Choose the location closest to you. Players find lobbies near them, and with a VPN that is far away your lobby is listed there and everybody has a high ping. Some VPNs also stop others from joining. Mullvad works well.
5.  **Check your NAT type and ports,** see [FAQ 12](https://github.com/notnightwolf/cleanopsT7/wiki/Frequently-Asked-Questions#12-why-can-my-friends-not-join-me).

**You can't start hosting?** The button tells you the reason. Most often you have to open the Multiplayer menu first, or leave a public lobby. More: [P2P Hosting](https://github.com/notnightwolf/cleanopsT7/wiki/Full-Explanation-of-the-Ingame-User-Interface#p2p-hosting)

## 19. How do I play DLC maps?

**You own the DLC:** just play. Leave **DLC Ownership** off, you don't need it.

**You don't own the DLC:** turn on **DLC Ownership** under [Tools > Spoofing](https://github.com/notnightwolf/cleanopsT7/wiki/Full-Explanation-of-the-Ingame-User-Interface#spoofing). It only works if:

*   **the files of the maps are on your PC.** Clean Ops doesn't contain them. Without them the game shows an error, a black screen or crashes. We don't provide the files, and we don't help with getting them.
*   **the host uses Clean Ops.** Official servers kick you when they play DLC maps.

Turn it off again when you play on official servers.

## 20. The game doesn't go online / "ABC" error / Multiplayer is greyed out

The game can't connect to the online services of Black Ops III. Errors like `A.B.-.-.F.G` are network errors of the game, they don't come from Clean Ops.

1.  **Try again.** Press **Play Online** in the main menu several times. Often it works after a few tries.
2.  **Check Steam:** it must be online, not in offline mode. Restart it, then restart the game.
3.  **Restart your router,** or try a VPN.
4.  **Wait:** the online services may be down. Try again later.

By default, the Clean Ops menu opens by itself once the game is online.

## 21. I don't get XP / My level or stats are wrong

**You don't get XP or lose your progress:** Stats Protection is on. It turns on by itself in P2P lobbies. After the match, choose **APPROVE & UPLOAD** to keep your progress. **DISCARD & RESTART** saves nothing. If you trust the host, you can turn it off under [Settings > Security](https://github.com/notnightwolf/cleanopsT7/wiki/Full-Explanation-of-the-Ingame-User-Interface#security).

**"Modded stats" warning:** look at the changes. If they fit your match, approve them. If you see something like level 1000, discard them. More: [Stats Protection](https://github.com/notnightwolf/cleanopsT7/wiki/Full-Explanation-of-the-Ingame-User-Interface#stats-protection)

**A cheater has already changed your stats:** we can't bring the old ones back, they are saved on the servers of the game. You can only reset them with **Fresh Start** in the game. That deletes all your progress in that mode. A changed level alone doesn't get you banned from Clean Ops.

**Stuck after a prestige?** Restart the game and play another match with Stats Protection off, on an official server or in a lobby you trust.

## 22. My controller doesn't work

1.  **Close the Clean Ops menu** with `Insert` or by pressing the **right stick**. While it's open, the controller moves in the menu and not in the game.
2.  **Check Steam Input:** right-click the game in Steam > Properties > Controller. Try it with Steam Input on and off, then restart the game.
3.  **Connect the controller before you start the game,** if possible with a cable.
4.  **Compare:** hold `Shift` at the start to run the game without Clean Ops. If it doesn't work there either, Clean Ops isn't the reason.

If it only fails with Clean Ops, create a ticket on our [Discord Server](https://discord.gg/3hR2ffzhfV) and tell us which controller you use.

## 23. How do I update or remove Clean Ops?

**Update:** Clean Ops updates itself when the game starts. If that fails, close the game, download the `d3d11.dll` from [cleanops.dev](https://cleanops.dev) and replace the old one in the game folder. You don't need the old updater program anymore.

**Play without it once:** hold `Shift` right after you start the game through Steam, until a message about Vanilla Mode appears. You aren't protected then, so don't play online like that.

**Remove:** close the game, then delete the `d3d11.dll` and the `cleanops` folder in the game folder. In Steam: right-click the game > Manage > Browse local files. Reinstalling the game doesn't remove these files.

***

_If your issue is not covered here, look through the [wiki](https://github.com/notnightwolf/cleanopsT7/wiki), ask in the #support-public channel or create a ticket in the #support channel on our [Discord Server](https://discord.gg/3hR2ffzhfV)._
