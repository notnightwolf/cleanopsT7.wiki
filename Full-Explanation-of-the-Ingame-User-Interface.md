# Startup Toast

If the patch has been injected successfully into the **Call of Duty: Black Ops 3** process, you will see a Toast Notification in the bottom right corner just at the end of the Startup Animation.

![Insert Toast](https://github.com/user-attachments/assets/b88dc0e5-e7e9-4f4a-a70a-36942be56c53)

From now on, you can access the Ingame User Interface by pressing the **"Insert"** key on your keyboard. This Hotkey can also be changed in the **"Settings"** Tab under [System](https://github.com/notnightwolf/cleanopsT7/wiki/Full-Explanation-of-the-Ingame-User-Interface#system) <sub>This also closes the Ingame User Interface.</sub>

> **Vanilla Mode:** If you wish to play without Clean Ops active for a session, hold the **SHIFT** key immediately after launching Black Ops 3 until a popup appears; Clean Ops will not load for that session.

# "Players" - Tab

Upon first opening the Ingame User Interface, the initial page you see is the **"Players"** tab.

![Players](https://github.com/user-attachments/assets/7db32bc2-bc6d-4823-8fe8-00052ce92646)

Here you can see a list of players connected, including yourself _(highlighted)_, friends _(highlighted)_, other players in your party, or even everyone in the lobby.

This list is divided into three columns:
* **"Flags"**  
  * Displays a generic **User Icon** (Color indicates status) or a **Crown Icon**. A **Crown** indicates the player is the Host of the current Party (if in menus) or the Host of the P2P Session.
* **"GamerTag"**  
  * Each row displays the name of a different user.
* **"SteamID"**  
  * Each row displays the last 5 digits of a SteamID64, click to copy the user’s entire SteamID64.

## User Settings

You can **click anywhere on a player's row** to open the small **Player Settings** window.

![Players + Player Settings Window](https://github.com/user-attachments/assets/ed0ff4fd-651d-49ce-b12e-a99b5ac40eae)

At the top of this window, you will see the **Gamertag** and **SteamID** of the selected player. 

*   **Name Detection:** If the player's In-game Name matches their Steam Name, only the In-game Name is shown. However, if they do not match (name spoofing), the real Steam Name will be displayed below in brackets `[...]`.

Below the name, you will have two clickable options:

* **"View Profile"**  
  * Opens the player’s Steam profile in the Steam Overlay.
* **"Report"**  
  * When clicked, the **Report Player Window** appears.

## Report Player Window

![Players + Player Settings Window + Report Window](https://github.com/user-attachments/assets/81cdb7e0-3d2f-47d9-8260-2a80809df891)

This window provides a list of common cheating behaviors to report. You can select one or more options using checkboxes:

  * **"Aimhacks"**
  * **"Wallhacks"**
  * **"Exploiting"**
  * **"Godmode"**

After selecting the relevant options, you can click **"Submit"** to send the report or **"Cancel"** to close the window without reporting. The patch will send information about the reported player to allow us to verify potential cheating and take action if necessary.

<sub>⚠ Please only report players for these reasons. Reporting **Once** is enough. **Note:** Reports can only be submitted while you are currently in a match with the player; the feature is unavailable pregame lobbies.</sub>

# "Sessions" - Tab

When selected, this opens the **"Sessions"** tab.

![Sessions](https://github.com/user-attachments/assets/3b5b6a4f-6df1-4c2b-b878-9ac875a6da45)

Here, you can see a list of sessions that currently have players connected. The list shown (Zombies, Campaign, Multiplayer) depends on which game mode you currently have selected in the main menu. If you are connected to a session, that row will be highlighted.

**Each row in the session list is clickable** to show more detailed information.

This list is divided into several columns:
* **"Type"**  
  * Displays the server icon (p2p or Dedicated).
* **"Region"**  
  * Displays the country code of the host.
* **"Mode"**  
  * Displays the current game mode.
* **"Map"**  
  * Displays the map being played or "in Lobby".
* **"DLC"**  
  * Indicates whether the session is hosting DLC maps, with a dash (—) representing a "normal" session and a check mark (✓) representing a "DLC" session.
* **"Clients"**  
  * Each row displays the current number of connected users and the maximum allowed.

## Session Details

When a row is clicked, a small **Session Details** window appears on the right side of the UI.

![Sessions + Server Info Window](https://github.com/user-attachments/assets/d781eae2-cd53-4a78-bd2c-cbc4ddc55514)

In this window, you will see more detailed information about the session's location. The clickable **"Join Session"** button allows you to join any session you select in the browser.

## "Region Filter"

Above the list on the left side, there is a clickable dropdown menu that allows you to filter for a specific region if needed.

![Sessions + Region Dropdown](https://github.com/user-attachments/assets/8ca07c8a-c257-479b-b6ad-d4e0b428ea13)

To the right, it displays the total number of sessions currently found by the patch. Sessions without connected players will not appear in the session browser.

## Host Your Own Session (P2P)

At the top of the Sessions tab, you can configure your own P2P session.

![Sessions - Host](https://github.com/user-attachments/assets/877accbb-de8f-43b9-9c94-141c63070da9)

* **"Region"** (Dropdown)
  * Allows you to advertise a specific region location for your lobby. This should be set to your own home region.
* **"Min Players"**
  * Allows you to manually adjust the minimum player count required to start the match countdown.
* **"Force Host"**
  * Enables the P2P hosting feature. Once enabled, you must search for a standard Public Match (e.g., Team Deathmatch) using the normal in-game menus to open the lobby.
* **"Force Non-Dlc Lobby"**
  * Checked by default, this ensures your lobby appears as a base-game lobby and restricts the map pool accordingly to allow more players to join. Unchecking this allows for DLC map gameplay.

> **⚠ Security Warning:** Due to technical limitations, hosting a P2P session does expose your IP address to anyone using a similar tool, even if they are not connected to your session. We highly recommend using a VPN to protect yourself if you choose to host.

# "Tools" - Tab

When selected, this opens the **"Tools"** tab, which contains several expandable submenus.

![Tools](https://github.com/user-attachments/assets/101ccdcd-5383-46cd-8673-78b9f4e02b34)

## **"Host Only"**

This Submenu contains options that are only available when you are the host of a game. You can only host games in **Custom Games**, **Story Mode**, or **Zombies Mode**.

<sub>**Note:** These settings do **not** apply to P2P Sessions created via the Sessions tab.</sub>

![Tools - Host Only](https://github.com/user-attachments/assets/24ac5051-a91d-41ae-bd86-d8dd4c7d8be6)

Here, you can select from different **Game Modes** and **Maps** using dropdown menus. Once you’ve made your selection, click the **arrow icon** next to the dropdown to confirm your choice.

Below these dropdown menus, you will find several buttons:

* **"Launch"**  
  * Launches the game immediately without a 10-second timer.
* **"End"**  
  * Ends the current game session instantly.
* **"Restart"**  
  * Fully restarts the current game session.
* **"Fast Restart"**  
  * Instantly restarts the current game session without reloading assets.

## "Spoofing"

This Submenu lets you edit your in-game **Clan Tag**, **Username**, and networking flags.

![Tools - Spoofing](https://github.com/user-attachments/assets/7b6e10ec-13d1-4376-b9f6-2bb4d2df3540)

Simply enter a custom **Clan Tag** or **Username** of your choice. Once you’ve made your selection, click the **arrow icon** to confirm. When you restart your game, the last Name and Clan Tag you entered here will automatically be reused.


* **"Spoof DLC"**
  * This Checkbox will allow you to play DLC Maps in Private Games if the Host has them. This only works if you have the files for the selected map.

* **"Spoof Black Market"**
  * This Checkbox temporarily unlocks all Black Market items for as long as Clean Ops is running.

* **"Spoof NAT Type"**
  * Forces your NAT Type to appear as "Open". This can be helpful for resolving issues when trying to join or create a party with friends.

## "Theater"

This Submenu allows access to specific player replays.

![Tools - Theater](https://github.com/user-attachments/assets/8e7c2b2f-ef5d-466f-b4ee-6485c1596bbb)

You can enter any User's SteamID64 to view their recent games in Theater mode. Simply enter an ID, click the Arrow to confirm, then navigate to the Theater mode in Black Ops 3. <sub>This Feature is mainly used by Cleanops-Admins to process User-Reports.</sub>

## Troubleshooting

The **"Troubleshooting"** Submenu is designed to help you quickly recover from certain in-game issues, such as being stuck in a loading screen, experiencing a bluescreen or frequent Disconnects.

![Tools - Troubleshooting](https://github.com/user-attachments/assets/fe861036-9b88-4486-8069-5b7784d9c2b4)

It includes several tools:

* **"Server Disconnect"**
  * Instantly disconnects you from your current server. Useful if you're stuck in a match through normal means.

* **"Reload Lobby"**
  * Reloads your current lobby state. This can help if the game fails to transition properly between menus.

<sub>These tools are intended to provide quick, non-invasive recovery options without needing to restart the entire game.</sub>

* **"Loop Join"** 
  * This  feature makes it significantly harder to be kicked out of a running multiplayer match.

  > **⚠ Important: Loop Join should only be enabled in rare cases where you are experiencing frequent disconnects.** When activated, no other players can connect to your session.

## "Experimental"

Contains new features that are currently in testing.

![Tools - Experimental](https://github.com/user-attachments/assets/1160c0c9-32cc-4aac-9b3f-8a6bc33e7205)

* **"Viewmodel Position"**
  * Adjusts the position of your weapon model on the screen (Field of View). Use the `-` and `+` buttons to adjust the value between **0** (Default) and **5**.

# "Settings" - Tab

When selected, this opens the **"Settings"** tab, which contains several expandable submenus.

![Settings](https://github.com/user-attachments/assets/3f3b1095-3876-4fed-92f8-5912e4fd7e93)

## "Appearance"

The **"Appearance"** submenu allows you to customize various visual aspects of the interface.

![Settings - Appearance](https://github.com/user-attachments/assets/ecaa9e3d-ad2c-4420-bdaa-dd49ac1b9447)

* **"Primary Color"**
  * Adjusts the primary color of the interface. You can manually modify the RGB and alpha values or click the color square to open the **Color Picker**.

    ![Settings - Appearance + Color Picker](https://github.com/user-attachments/assets/aca5651f-adbf-4860-bb4d-f627ad9dfd54)

* **"Secondary Color"**
  * Adjusts the secondary color of the interface, used for highlights and accents. The same **Color Picker** functionality is available here.

* **"Background"**
  * Lets you choose a custom background image for the interface from the dropdown list.

    ![Settings - Appearance + Background Image](https://github.com/user-attachments/assets/2560b69b-5cd8-44cc-a434-c44a55f1c50e)

* **"Darkness"**
  * A Slider to adjust the brightness of the interface background. A higher value darkens the background for better text visibility.

* **"Sync Color With In-Game UI"**
  * Syncs the primary color with the in-game UI elements.

## "ImGui Toasts"

The **"ImGui Toasts"** submenu allows you to toggle on or off various in-game notifications that appear in the bottom right corner.

![Settings ImGui Toasts](https://github.com/user-attachments/assets/244ad2b3-9827-439e-85b4-fc6ce0a05bec)

* **"Info Requests"**
  * A Player requesting your ingame Information, either to join your Game, track your online Status or to possibly try to harm you.

* **"Blocked Info Requests"**
  * An Attempt to request your ingame Information has been blocked by Clean Ops.
* **"Exploit Attempts"**
  * Notifiying you that a Player has possibly attempted to harm you (crashes, kicks, etc.).

## "Protections"

The **"Protections"** submenu allows you to toggle specific security layers.

![Settings - Protections](https://github.com/user-attachments/assets/495eed8e-8ac5-4d93-8c05-dc7f59bf5949)

* **"Networking"**
  * Decide who can request your ingame Information. Protects you from just anyone trying to join your Party, tracking your online Status or possibly trying to harm you.

* **"Advanced IP-Spoofing"**
  * Masks your IP address from players using specific tools. <sub>**Note:** When enabled, the party must be formed **before** queuing or joining a server.</sub>

* **"Stats Protection"**
  * Prevents malicious modification of your game stats. This completely disables earning XP, weapon XP, camo progress, etc. This setting is automatically enabled when joining a P2P session, but can be manually disabled if you decide to trust the host.

## "Discord"

This Submenu provides Discord related features.

![Settings - Discord](https://github.com/user-attachments/assets/52ed8c22-4567-411a-a5fd-b03d136cf72e)

You can choose to disable the "Discord Rich Presence" and join our Discord server from here. 😁

## "System"

This submenu provides Cleanops-related options.

![Settings - System](https://github.com/user-attachments/assets/701be90b-5dce-4d24-8780-4ef70403a601)

* **"Open UI on Startup"**
  * Determines whether the Cleanops UI should automatically open when the game starts.

* **"Disable Disconnect Key - F2"**
  * Disables the "F2" key from acting as a disconnect shortcut.

* **"Hotkey Value"**
  * Allows you to change the hotkey that opens the UI. Click the arrow to apply. <sub>Valid values can be found via the ["available hotkeys"](https://learn.microsoft.com/en-us/windows/win32/inputdev/virtual-key-codes) button.</sub>

* **"Open Directory"**
  * Opens the Cleanops folder inside your game directory where backgrounds, logs, and config files are stored.

* **"Disable Clean Ops"**
  * Renames the `d3d11.dll` to `d3d11.dll.disabled` to prevent Clean Ops from loading. **Note:** You must restart the game for this change to take effect. 
  * Manual Removal: While the game is not running, navigate to your game's root directory (e.g., `C:\Program Files (x86)\Steam\steamapps\common\Call of Duty Black Ops III`) and delete the `d3d11.dll` file.

# "Logs" - Tab

When selected, this opens the **"Logs"** tab.

![Logs](https://github.com/user-attachments/assets/ed75be87-6042-4f35-8374-e8ef0eced126)

Here you will be able to see a record of previous events and Chatlogs, which may be helpful to identify any issues. These Logs are saved to the `cleanops\logs` folder inside your game directory.