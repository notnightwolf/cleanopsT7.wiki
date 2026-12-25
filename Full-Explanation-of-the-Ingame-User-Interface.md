This page explains every part of the Clean Ops menu.

**On this page**

- [Opening the menu](#opening-the-menu)
- [Players](#players): who is in your lobby, and [reporting a player](#reporting-a-player)
- [Sessions](#sessions): find and join a match, and [P2P Hosting](#p2p-hosting)
- [Tools](#tools): [Spoofing](#spoofing), [Enhancements](#enhancements), [Custom Games](#custom-games), [Theater](#theater), [Profile Snapshot](#profile-snapshot)
- [Settings](#settings): [Appearance](#appearance), [Security](#security), [System](#system), [Notifications](#notifications), [Discord](#discord)
- [Logs](#logs)
- [Pages that open when they are needed](#pages-that-open-when-they-are-needed): [Join Requests](#join-requests), [Stats Protection](#stats-protection), [Workshop Protection](#workshop-protection)

# Opening the menu

The menu opens by itself once the game has started. After that, press `Insert` to open or close it. On a controller, press and hold the right stick to open it, and press it again to close it.

You can change the key and turn off the automatic opening under [Settings > System](#system).

**Using the menu:** just use your mouse. Click tabs, buttons and players, drag sliders, and scroll through lists with the mouse wheel.

You can also use a controller, or only the keyboard:

| | Controller | Keyboard |
|---|---|---|
| Move | Left stick or D-pad | Arrow keys |
| Select | `A` | `Enter` |
| Go back | `B` | `Esc` |
| Change the tab | `LB` / `RB` | `Q` / `E` |

**Move and resize:** drag the menu by its background to move it. Drag the bottom right corner to change its size. Clean Ops remembers both.

**Connection status:** the light at the bottom right shows whether you are connected to Steam, Demonware (the online service of the game) and Clean Ops. `ONLINE` means that all three work. Otherwise it names what is missing. Move the mouse over it to see the details.

**Playing without Clean Ops:** hold `Shift` right after you start the game, until a message about Vanilla Mode appears. Clean Ops isn't loaded for this session.

# Players

Shows everyone in your lobby or match. In a match with teams, the list is split into your team and the enemy team, with score, kills, deaths and ping.

![Players](images/players.jpg)

Tags next to a name:

| Tag | Meaning |
|---|---|
| `YOU` | This is you |
| `HOST` | The host of the lobby |
| `FRIEND` | On your Steam friends list |
| `FLAGGED` | On the cheater list, or uses a fake Steam ID |

If you aren't in a lobby, the tab offers to host one or to find a session.

## Player Details

Click a player to open their details on the right.

![Player Details](images/player-details.jpg)

- **Steam name:** the name on their Steam profile. It can differ from the name in the game.
- **Steam ID:** their SteamID64. **COPY ID** copies it.
- **Identity:** whether Clean Ops has checked their Steam ID (`Verified`, `Checking ...` or `Flagged`).
- **STEAM PROFILE:** opens their profile in the Steam overlay.

## Reporting a Player

Choose one or more reasons under **Report for cheating**, then click **SEND REPORT**.

| Reason | Use it for |
|---|---|
| **Aimbot** | Aims on its own: soft aim, triggerbots, hard-locking snaps |
| **Wallhack** | Sees players through walls |
| **Exploiting** | Lags, crashes or kicks other players |
| **Godmode** | Can't be killed, or is invisible |

- Reports work in public Multiplayer, while you are in a match with the player.
- One report per player, per match is enough.
- Please report cheating only. Insults, camping or annoying weapons are not a reason for a ban.
- Flagged players don't need a report.

# Sessions

Shows the sessions you can join. The list follows the mode you have open in the game: Multiplayer, Zombies or Campaign.

![Sessions](images/sessions.jpg)

- **Search** by mode, map, country or session ID.
- **P2P only** shows only lobbies hosted by players, no official servers (Multiplayer only).
- **Hide empty** hides sessions without players. It is on by default.
- **Sort** the list with a click on a column title.

Tags in the list: `P2P` is a lobby hosted by a player, `HC` is a Hardcore mode, `DLC` needs the map packs.

## Joining a session

Click a session to see its map, players, ping and location, then click **JOIN SESSION**. In the session you are in, the button changes to **LEAVE SESSION**.

**Empty official servers:** turn off **Hide empty** to see them. You choose the game mode the server starts with, and in Multiplayer also whether it may use DLC maps. You can start up to 3 of them per minute.

> Public Multiplayer needs a connection to Clean Ops. If it is lost for more than a few minutes, public matches are locked until it is back. Zombies, Campaign and Custom Games still work.

## P2P Hosting

Host a public lobby on your own PC, for example when the official servers are down. Every Black Ops III player can find and join it, not just Clean Ops users.

Open the page with **HOST A LOBBY** in the Sessions or Players tab.

![P2P Hosting](images/hosting.jpg)

1. Open **Multiplayer** in the game. You must be the leader of your party.
2. Choose the lobby settings and click **START HOSTING**. Clean Ops opens the public lobby for you.
3. The match starts when enough players have joined. Vote for a map and play. After the match, everyone returns to the lobby.

| Lobby setting | What it does |
|---|---|
| **Players needed to start** | From 2 to 6. You can change it at any time, even while hosting. |
| **Game mode** | The mode of your lobby. Hardcore modes rarely fill. It is fixed while you host. |
| **DLC maps** | `OFF` fills faster, because many players don't own the DLC maps. For `ON` you need all map packs. It is fixed while you host. |
| **Location** | Found automatically. Other players see the country in their list. |

**Stopping:** use **STOP HOSTING** in the lobby. During a match the button is **END GAME**. It works once nobody else is in the match, and your lobby stays open.

**You can't leave a match you host while others play in it.** It would end for everyone.

> **About your IP address:** when you host, players in your lobby could see your IP address with a mod menu or network tools. Someone could use it to knock you offline (DDoS), but that's rare. A VPN like [Mullvad](https://mullvad.net/) hides it.

# Tools

## Spoofing

![Spoofing](images/spoofing.jpg)

- **Name and Clantag:** type a clantag, a name or both, then click **APPLY**. The text above the fields says how other players see you, and when they will see the new name. An empty name brings back your Steam name. Clean Ops uses the name again after a restart.
- **DLC Ownership:** play DLC maps you don't own, with hosts who use Clean Ops. You need the DLC files on your PC. Official servers that play DLC maps kick you while this is on.
- **Black Market:** use DLC weapons, camos, outfits and Mega GobbleGums you don't own.
- **Open NAT Type:** your NAT type counts as Open, so the game doesn't refuse a connection because of it. It doesn't change your network, see [FAQ 12](https://github.com/notnightwolf/cleanopsT7/wiki/Frequently-Asked-Questions#12-why-can-my-friends-not-join-me).

## Enhancements

![Enhancements](images/enhancements.jpg)

- **FOV Scale:** higher shows more around you. It doesn't work in public Multiplayer, it would be unfair there.
- **Viewmodel Position:** the distance of your weapon to the camera.
- **Colored In-Game Text:** shows the game's own menu text in your secondary color.
- **Same Names Everywhere:** shows a player's name and clantag the same way everywhere, in the game and in the Clean Ops menu. Only you see the difference.
- **Skip Intro Movie:** no intro movie, from the next game start on.

## Custom Games

For matches you host yourself. It doesn't work for P2P lobbies, these have [their own page](#p2p-hosting).

![Custom Games](images/custom-games.jpg)

**In a Custom Games lobby** (Multiplayer): pick the map and the mode, then click **START GAME**.

**During the match:**

- **FAST RESTART** restarts without loading the map again.
- **RESTART** loads the map again.
- **END GAME** ends the match.

## Theater

![Theater](images/theater.jpg)

- **Recent games of a player:** enter a SteamID64 and click **LOAD**. Their last matches then show up in the game's Theater, where you can watch them. Click **LOAD** with an empty field to go back to your own.
- **X-Ray:** shows players through walls in films, teammates in blue and enemies in red. Choose **Enemies** or **Both teams**.
- **From your recent matches:** verified players you played with since the game started. Click one to put their Steam ID into the field.

## Profile Snapshot

Choose the picture on your Combat Record. The page works in the main menu, while the game is connected to Demonware.

![Profile Snapshot](images/profile-snapshot.jpg)

- **Upload JPEG** adds a picture from your PC. Uploads are private.
- Click a picture, then **USE AS SNAPSHOT** to show it on your Combat Record, or **DELETE** to remove it.

# Settings

A line under the name of a page tells you what you have changed there.

## Appearance

![Appearance](images/appearance.jpg)

- **Colors:** the primary color is for panels and bars, the secondary color for highlights. A click opens the color picker, which also takes HEX, RGB and HSV values. **DEFAULT** brings back the original color.
- **Background:** click **OPEN FOLDER**, put your own pictures or GIFs into the folder (`.jpg`, `.png` or `.gif`), then pick one.
- **Backdrop Darkness:** higher makes the background darker and the text easier to read.
- **Steam Avatars:** shows Steam profile pictures in the Players tab. Off shows initials.

## Security

![Security](images/security.jpg)

**Connectivity Filter:** who can connect to you over Steam. Party Privacy in the game follows this setting.

| Option | Meaning |
|---|---|
| **Everyone** | Anyone can connect to you and could see your IP address. |
| **Friends** (default) | Only your Steam friends can connect to you. |
| **Block all** | Nobody can connect to you, so friends can't join you either. |

**Join Approval:** whether you are asked before someone joins you. In P2P lobbies you host, you are only asked for your party.

| Option | Meaning |
|---|---|
| **Never** | Players get in right away. |
| **Strangers** (default) | You are asked about players who aren't your friends. |
| **Everyone** | You are asked about everyone. |

How to answer: [Join Requests](#join-requests).

**IP Spoofing:** always on. It hides your IP address from other players. Hosts, players in lobbies you host, your party and friends could still see it with a mod menu or network tools. With the Connectivity Filter on **Everyone** the protection is limited.

**Network Password:** you can only play with people who use the same password. Leave it empty to play normally. It isn't saved and is empty after a restart. It doesn't work together with the password of the t7patch.

**Stats Protection:** after a match you see what changed in your stats and decide if it's saved. It turns on by itself when you join a P2P lobby, and off when you join an official server or host. More: [Stats Protection](#stats-protection).

## System

![System](images/system.jpg)

- **Menu Hotkey:** opens and closes the menu. Click the key, then press the new one.
- **Quick-Leave Hotkey:** leaves the match at once (default `F2`). It doesn't work in a P2P match you host. The **X** next to it removes the key.
- **Open on Startup:** the menu opens by itself when the game starts.
- **Your Files:** opens the `cleanops` folder with your settings, logs and backgrounds.
- **Restore Defaults:** resets every option and the menu size. Needs a second click.

Some keys can't be hotkeys because the menu needs them: the arrow keys, `Enter`, `Esc`, `Q`, `E`, `W`, `A`, `S`, `D`, `F7` and `F8`.

**To disable or remove Clean Ops,** see the [README](https://github.com/notnightwolf/cleanopsT7#uninstallation--disabling).

## Notifications

![Notifications](images/notifications.jpg)

Choose which toast notifications you see:

- **Info Requests:** someone asks for your lobby info, for example to join you. Off by default.
- **Exploit Attempts:** someone tries to crash, kick or exploit you. On by default.

All other toast notifications always show. Everything is also in the [Logs](#logs) tab.

## Discord

![Discord](images/discord.jpg)

- **Discord Rich Presence:** your Discord profile shows the map and mode you play.
- **Community:** opens our Discord server, with news, updates and help.

# Logs

Shows what Clean Ops blocks and does for you while the game runs, and the chat.

![Logs](images/logs.jpg)

- **Search** for players, IDs and messages.
- **Filter** by level: All, Info, Success, Warning or Error.
- **Summary:** counts the entries by kind. Click a kind to see only those.
- **Click an entry** to see all of it. If it names a player, you can open their Steam profile or copy their ID.
- **COPY ALL** copies the whole list, **OPEN FOLDER** opens the log files, **CLEAR LOG** empties the list.

Every game start begins a new log file in the `cleanops\logs` folder of your game directory. If you ask for help on Discord, attach the newest one.

# Pages that open when they are needed

These pages aren't in the tab bar. They appear when you have something to decide.

## Join Requests

When someone wants to join you, a card in the corner shows who it is and who they bring along. Press `F7` to accept or `F8` to decline, or open the menu and answer there.

![Join request](images/join-request.jpg)

- Nobody gets in until you accept. Without an answer they are declined after 25 seconds.
- Your answer also counts when they ask again within a minute.
- If you are in somebody else's lobby, their game only waits 10 seconds. Accept anyway, then they can join again.

Change who has to ask under [Settings > Security > Join Approval](#security).

## Stats Protection

A malicious host can change your stats, for example to level 1000. With Stats Protection on, Clean Ops holds back your stats after the match and shows you every change.

![Stats Protection](images/stats-protection.jpg)

- **APPROVE & UPLOAD** saves the stats of this match.
- **DISCARD & RESTART** saves nothing. The game closes and restarts through Steam.

Suspicious changes are marked in red. If you see any, discard them unless you are sure.

## Workshop Protection

Some servers ask your game to download Workshop content. Clean Ops blocks that and lets you decide about every item.

![Workshop Protection](images/workshop-protection.jpg)

- **ALLOW** subscribes to the item on Steam and downloads it. You can unsubscribe there at any time.
- **DENY** drops the request, nothing is downloaded.
- **WORKSHOP** opens the item's page in the Steam overlay, so you can check it first.

Only allow content you trust. Maps and mods can run their own code on your PC.
