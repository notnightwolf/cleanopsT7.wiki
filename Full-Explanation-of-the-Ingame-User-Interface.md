# Startup Toast

If the patch has been injected successfully into the **Call of Duty: Black Ops 3** process, you will see a Toast Notification in the bottom right corner just at the end of the Startup Animation.

![Insert Toast](https://github.com/user-attachments/assets/2f2d1c36-30e1-462c-8087-dc11074e22c1)

From now on, you can access the Ingame User Interface by pressing the **"Insert"** key on your keyboard. <sub>This also closes the Ingame User Interface.</sub>

To Change this Key, navigate to your cleanops folder inside your Game directory and change the Value inside the "hotkey.txt" file to any of [these](https://learn.microsoft.com/en-us/windows/win32/inputdev/virtual-key-codes) "0x.." Values.

# "Players" - Tab

Upon first opening the Ingame User Interface, the initial page you see is the **"Players"** tab.

![Player Tab](https://github.com/user-attachments/assets/cc6c3109-8266-499a-9ca4-1090411cae52)

Here you can see a list of players connected, including yourself _(highlighted)_, friends _(highlighted)_, other players in your party, or even everyone in the lobby.

This list is divided into three columns:
* **Wrench Icon**  
  * Each row contains a clickable [user icon](https://github.com/notnightwolf/cleanopsT7/wiki/Full-Explanation-of-the-Ingame-User-Interface#user-icon).
* **"Name"**  
  * Each row displays the name of a different user.
* **"SteamID64"**  
  * Each row displays the last 4 digits of a SteamID64, click to copy the user’s entire SteamID64.

## User Icon

When clicked, a small **Player Settings** window appears.

![Player Tab - Player Settigns Window](https://github.com/user-attachments/assets/ae87192f-3056-45e0-ba09-01015e038a4d)

At the top of this window, you will see the **in-game username** and **Steam username** of the selected player. Below, you will have several clickable options:

* **"Vote Kick"**  
  * Initiates an ingame votekick function. This only works when a majority of players in the lobby can vote (requires an ingame menu like cleanopsT7). <sub>Note: This action will be announced on the server along with your ingame name, potentially making you a target for malicious behavior from other players.</sub>
* **"Vote Ban"** _(temporary)_  
  * Initiates an ingame temporary voteban function, only working if a majority of players can vote (requires an ingame menu like cleanopsT7). The targeted player may temporarily be unable to rejoin the server. <sub>Note: This action will be announced on the server along with your ingame name, potentially making you a target for malicious behavior from other players.</sub>

The options above are only available for players not yet on our confirmed cheater list, giving you the ability to take action yourself immediately.

* **"View Steam Profile"**  
  * Opens the player’s Steam profile in the Steam Overlay.
* **"Report"**  
  * When clicked, the patch will send information about the reported player to allow us to verify potential cheating and take action if necessary. <sub>Please only report players for cheating; we will not take action for any other reason. Reporting **Once** is enough.</sub>

# "Servers" - Tab

When selected, this opens the **"Servers"** tab.

![Server Tab](https://github.com/user-attachments/assets/bec1f652-3edf-4cde-8991-a37810ecafb8)

Here, you can see a list of servers that currently have players connected. If you are connected to a server, that row will be highlighted.

This list is divided into three columns:
* **"Server"**  
  * Each row is [clickable](https://github.com/notnightwolf/cleanopsT7/wiki/Full-Explanation-of-the-Ingame-User-Interface#server-info) and shows information about the current game mode, map and the server’s location.
* **"Clients"**  
  * Each row displays the current number of connected users and the maximum allowed.
* **"DLC"**  
  * Each row indicates whether the server is hosting DLC maps, with a dash (—) representing a "normal" server and a check mark (✓) representing a "DLC" server.

## Server Info

When clicked, a small **Server Info** window appears.

![Server Tab + Server Info Window](https://github.com/user-attachments/assets/d319fb33-99ae-43bf-be83-914013c3e72d)

In this window, you will see more detailed information about the server's location. The clickable **"Join Server"** button allows you to join any server you select in the server browser.

## "Region-Filter"

Above the list on the left side, there is a clickable dropdown menu that allows you to filter for a specific region if needed.

![Server Tab - Region Dropdown](https://github.com/user-attachments/assets/61bacd23-7151-47ef-ae46-dba1d18d5329)

To the right, it displays the current number of servers found by the patch. Servers without connected players will not appear in the server browser.

# "Tools" - Tab

When selected, this opens the **"Tools"** tab, which contains three expandable submenus.

![Tools](https://github.com/user-attachments/assets/606f2f04-5d52-40c2-9a95-1843cf4d5c76)

## **Host Only / Voting**

The first two submenus provide several game options.

![Tools - Game + Voting](https://github.com/user-attachments/assets/b0f44f3e-3141-43e4-922e-45a61906ccdf)

### "Host Only"

This menu contains options that are only available when you are the host of a game. You can only host games in **Custom Games**, **Story Mode**, or **Zombies Mode**.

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

### "Voting"

This submenu provides the ability to start a majority vote on **Maps** and **Game Modes**. Here, you can select from different Game Modes and Maps using dropdown menus. Once you’ve made your selection, click **"vote"** next to the dropdown to confirm your choice.

* Initiates an ingame voting function. This only works when a majority of players in the lobby can vote (requires an ingame menu like cleanopsT7). <sub>Note: This action will be announced on the server along with your ingame name, potentially making you a target for malicious behavior from other players.</sub>

## "Spoofing"

The third submenu, **"Spoofing"**, lets you edit your in-game **Clan Tag** and **Username**.

![Tools - Spoofing](https://github.com/user-attachments/assets/24bbaaeb-82c2-4e2d-a032-c879cf378620)

Simply enter a custom **Clan Tag** or **Username** of your choice. Once you’ve made your selection, click the **arrow icon** next to the dropdown to confirm your choice. When you restart your game with the patch, the last Name and Clan Tag you entered here will automatically be reused.


* **"Spoof DLC"**
  * This Checkbox, will allow you to play DLC Maps in Private Games, if either you or another Cleanops User is Host. This only works if you have the Files for the ingame selected Map. <sub>Note: We will not provide any Files in any way - ever.</sub>

# "Settings" - Tab  

When selected, this opens the **"Settings"** tab, which contains three expandable submenus.

![Settings](https://github.com/user-attachments/assets/bd9bf1e8-5732-491b-bff5-a0cce271f207)

## "Appearance"

The **"Appearance"** submenu allows you to customize various visual aspects of the interface.

![Settings - Appearance](https://github.com/user-attachments/assets/898b54ab-63d2-4294-84c6-5de87fa2a69d)

* **"Primary Color"**
  * Adjusts the primary color of the interface. You can manually modify the RGB and alpha values or click the color square to open the **Color Picker**.

    ![Settings - Appearance - Color Picker](https://github.com/user-attachments/assets/d94df79b-0fc5-462d-a3a0-a82ceff5572f)

* **"Secondary Color"**
  * Adjusts the secondary color of the interface, used for highlights and accents. The same **Color Picker** functionality is available here.

* **"Background"**
  * Lets you choose a custom background image for the interface.

    ![Settings - Appearance - Background Image](https://github.com/user-attachments/assets/94932bad-266b-4010-bbbb-929b23e92254)

* **"Darkness"**
  * A Slider to adjust the brightness of the interface background. A higher value darkens the background for better text visibility.

* **"Sync Color With In-Game UI"**
  * Syncs the primary color with the in-game UI elements.

* **"Font"**
  * Let's you choose a different Font to be used in the Cleanops User Interface.

    ![Settings - Appearance - Font](https://github.com/user-attachments/assets/208012b1-76f6-46a5-a64b-63bb3fe259e4)

* **"Font Size"**
  * A Slider to adjust the Font Size in the Cleanops User Interface as not every Font scales the same.


* **"Open Directory"**
  * Opens the Cleanops Folder inside your Black Ops 3 Directory. Background Images, Fonts and options files are stored here. You can place your own Image- or Font Files inside the "backgrounds" and "fonts" Folders within this directory to use them in Cleanops.

## "ImGui Toast"

The **"ImGui Toasts"** submenu allows you to toggle on or off various in-game notifications that appear in the bottom right corner.

![Settings - ImGui Toasts](https://github.com/user-attachments/assets/3ae2c3be-ae88-4bcc-b198-ad674f642e13)

These toasts are triggered by different actions, such as:

* **"Info Requests"**
  * A Player requesting your ingame Information, either to join your Game, track your online Status or to possibly try to harm you.

* **"Blocked Info Requests"**
  * An Attempt to request your ingame Information, has been blocked by cleanops.

* **"Info Responses"**
  * The Server or Player you may have tried to join, responded with ingame Information.

* **"Prevented Lobby joins"**
  * A Player, that tried to join your Lobby through your SteamID64, has been prevented from joining the Lobby.

* **"Exploit attempts"**
  * Notifiying you that a Player has possibly attempted to harm you (display popups, crash your game, kick you out, etc.).

You can selectively enable or disable these toast notifications by checking/unchecking the corresponding boxes. This allows you to customize which events you receive notifications for.

## "Protections"

The **"Protections"** submenu allows you to toggle on or off certain types of Protections.

![Settings - Protections](https://github.com/user-attachments/assets/c8327072-4aad-490b-a47a-3c5847bb67e9)

* **"Info Requests"**
  * Decide who can request your ingame Information. Protects you from just anyone trying to join your Party, tracking your online Status or possibly trying to harm you.

* **"Lobby Joining"**
  * Decide on who can join your Lobby through your SteamID64, possibly stopping someone from following you onto a Server.

* **"Voice Chat"**
  * Decide who you can hear on voicechat. (personal preference)

For every one of these options you can choose to allow "Everyone", "Friends Only" _(Steam Friends)_ or simply "None", inside each dropdown menu.

![Settings - Protections - Select](https://github.com/user-attachments/assets/8c4256ab-0211-4296-a3e8-e5f86e973f32)

# "Logs" - Tab

When selected, this openes the **"Logs"** - tab.

![Logs](https://github.com/user-attachments/assets/50db2336-8bea-41ea-9c27-b0f4ecebaf83)

Here you will be able to see a record of previous events, this may be helpful to identify any issues you are experiencing. These Logs get saved to the cleanops\logs folder inside your game directory.