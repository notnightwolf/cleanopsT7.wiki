# Startup Toast

As soon as the patch is injected into the **Call of Duty: Black Ops 3** process, you will see a Toast Notification in the bottom right corner.

![Insert Toast](https://github.com/user-attachments/assets/2f2d1c36-30e1-462c-8087-dc11074e22c1)

From now on, you can access the Ingame User Interface by pressing the **"Insert"** key on your keyboard. <sub>This also closes the Ingame User Interface.</sub>

To Change this Key, navigate to your cleanops folder inside your Game directory and change the Value inside the "hotkey.txt" file to any of [these](https://learn.microsoft.com/en-us/windows/win32/inputdev/virtual-key-codes) "0x.." Values.

# "Players" - Tab

Upon first opening the Ingame User Interface, the initial page you see is the **"Players"** tab.

![Player Tab](https://github.com/user-attachments/assets/092bd078-20c1-4f2f-b3b3-139865ba73fe)

Here you can see a list of players connected, including yourself _(highlighted)_, friends _(highlighted)_, other players in your party, or even everyone in the lobby.

This list is divided into three columns:
* **Wrench Icon**  
  * Each row contains a  clickable [user icon](https://github.com/notnightwolf/cleanopsT7/wiki/Full-Explanation-of-the-Ingame-User-Interface#user-icon).
* **"Name"**  
  * Each row displays the name of a different user.
* **"SteamID64"**  
  * Each row displays the last 4 digits of a SteamID64, click to copy the user’s entire SteamID64.

## User Icon

When clicked, a small **Player Settings** window appears.

![Player Tab - Player Settigns Window](https://github.com/user-attachments/assets/5ca19ab7-a504-46b9-980b-8bde9f7e2f60)

At the top of this window, you will see the **in-game username** and **Steam username** of the selected player. Below, you will have several clickable options:

* **"Vote Kick"**  
  * Initiates an ingame votekick function. This only works when a majority of players in the lobby can vote (requires an ingame menu like cleanopsT7). <sub>Note: This action will be announced on the server along with your ingame name, potentially making you a target for malicious behavior from other players.</sub>
* **"Vote Ban"** _(temporary)_  
  * Initiates an ingame temporary voteban function, only working if a majority of players can vote (requires an ingame menu like cleanopsT7). The targeted player may temporarily be unable to rejoin the server. <sub>Note: This action will be announced on the server along with your ingame name, potentially making you a target for malicious behavior from other players.</sub>

The options above are only available for players not yet on our confirmed cheater list, giving you the ability to take action yourself immediately.

* **"View Steam Profile"**  
  * Opens the player’s Steam profile in the Steam Overlay.
* **"Report"**  
  * When clicked, the patch will send information about the reported player to allow us to verify potential cheating and take action if necessary. <sub>Please only report players for cheating; we will not take action for any other reason.</sub>

# "Servers" - Tab

When selected, this opens the **"Servers"** tab, you will be greeted with an Info-Page and a clickable Button **"Enable Server-Browser"**.

![Servers Tab - Enable Button](https://github.com/user-attachments/assets/4235233f-4516-4979-9b74-3e174ea3248f)

When pressed, the Info-Page will be replaced with the Server-Browser.

![Server Tab](https://github.com/user-attachments/assets/072cfeab-0c8f-402b-b1c4-b247f05e2312)

Here, you can see a list of servers that currently have players connected. If you have just enabled the Server-Browser, this list may take a moment to fully load. If you are connected to a server, that row will be highlighted.

This list is divided into three columns:
* **"Server"**  
  * Each row is [clickable](https://github.com/notnightwolf/cleanopsT7/wiki/Full-Explanation-of-the-Ingame-User-Interface#server-info) and shows information about the current game mode and the server’s location.
* **"Clients"**  
  * Each row displays the current number of connected users and the maximum allowed.
* **"DLC"**  
  * Each row indicates whether the server is hosting DLC maps, with a dash (—) representing a "normal" server and a check mark (✓) representing a "DLC" server.

<sub>Note: Once the ingame search has been used, the server browser will be region-locked. When the Server-Browser has been enabled, ingame queuing may not work as expected. To revert this, you must restart your game.</sub>

## Server Info

When clicked, a small **Server Info** window appears.

![Server Tab + Server Info Window](https://github.com/user-attachments/assets/e9dc619b-b749-42bb-8055-46af32595e05)

In this window, you will see more detailed information about the server's location. The clickable **"Join Server"** button allows you to join any server you select in the server browser.

## "Region-Filter"

Above the list on the left side, there is a clickable dropdown menu that allows you to filter for a specific region if needed.

![Server Tab - Region Dropdown](https://github.com/user-attachments/assets/90733583-d34d-427e-9264-eef8bd39895b)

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

![Tools - Spoofing](https://github.com/user-attachments/assets/6ffc841b-a2a3-453c-bae3-620063ed2fb7)

Simply enter a custom **Clan Tag** or **Username** of your choice. Once you’ve made your selection, click the **arrow icon** next to the dropdown to confirm your choice. When you restart your game with the patch, the last Name and Clan Tag you entered here will automatically be reused.

# "Settings" - Tab  

When selected, this opens the **"Settings"** tab, which contains four expandable submenus.

![Settings](https://github.com/user-attachments/assets/e5a6e831-1e24-409c-8f26-3ef424434f66)

## "Appearance"

The **"Appearance"** submenu allows you to customize various visual aspects of the interface.

![Settings - Appearance](https://github.com/user-attachments/assets/3b37220b-99f3-4548-9304-1df20575b6e8)

* **"Primary Color"**
  * Adjusts the primary color of the interface. You can manually modify the RGB and alpha values or click the color square to open the **Color Picker**.

    ![Settings - Appearance - Color Picker](https://github.com/user-attachments/assets/e0c0662b-9e74-46b2-9d2b-761c32ff4978)

* **"Secondary Color"**
  * Adjusts the secondary color of the interface, used for highlights and accents. The same **Color Picker** functionality is available here.

* **"Background"**
  * Lets you choose a custom background image for the interface.

    ![Settings - Appearance - Background Image](https://github.com/user-attachments/assets/eada83a4-fb9f-4e0a-8efc-f0a061d5d525)

* **"Open Directory"**
  * Opens the folder where background images are stored. You can place your own image files in this directory to use them in the patch.

* **"Darkness"**
  * A Slider to adjust the brightness of the interface background. A higher value darkens the background for better text visibility.

* **"Sync Color With In-Game UI"**
  * Syncs the primary color with the in-game UI elements.

## "ImGui Toast"

The **"ImGui Toasts"** submenu allows you to toggle on or off various in-game notifications that appear in the bottom right corner.

![Settings - ImGui Toasts](https://github.com/user-attachments/assets/b460db49-735a-42dc-8444-f5f8fe58c2bc)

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

![Settings - Protections](https://github.com/user-attachments/assets/1bcae806-c283-407b-b20b-4d81c2267cb3)

* **"Info Requests"**
  * Decide who can request your ingame Information. Protects you from just anyone trying to join your Party, tracking your online Status or possibly trying to harm you.

* **"Lobby Joining"**
  * Decide on who can join your Lobby through your SteamID64, possibly stopping someone from following you onto a Server.

* **"Voice Chat"**
  * Decide who you can hear on voicechat. (personal preference)

For every one of these options you can choose to allow "Everyone", "Friends Only" _(Steam Friends)_ or simply "None", inside each dropdown menu.

![Settings - Protections - Select](https://github.com/user-attachments/assets/9f31b5eb-7522-4f60-be59-5646741df0d1)

## "Blacklist"

The **"Blacklist"** submenu simply gives you the Option to manually refresh the Blacklist. This may only be useful when a new Cheater has been added to the Blacklist while you are in a running game, otherwise the Blacklist updates automaticly. 

![Settings - Refresh Blacklist](https://github.com/user-attachments/assets/15240056-604a-42cb-a532-2c1067bb5352)

# "Logs" - Tab

When selected, this openes the **"Logs"** - tab.

![Logs](https://github.com/user-attachments/assets/50db2336-8bea-41ea-9c27-b0f4ecebaf83)

Here you will be able to see a record of previous events, this may be helpful to identify any issues you are experiencing. These Logs get saved to the cleanops\logs folder inside your game directory.