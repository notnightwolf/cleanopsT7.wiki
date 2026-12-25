# About Clean Ops

Clean Ops is a patch for the Multiplayer of *Call of Duty: Black Ops III* on Steam. It protects you from exploits, removes known cheaters from matches, and lets players host public lobbies themselves. It also runs in Zombies and Campaign.

If you have questions, ask on our [Discord](https://discord.gg/3hR2ffzhfV).

## Key Features

### P2P Hosting
- Any player can host a public lobby on their own PC. Every Black Ops III player can find and join it, not just Clean Ops users.
- The game stays playable when the official servers are down or full of problems, and it doesn't depend on anyone who pays for servers.
- It's for Multiplayer only. Zombies matches always run on the PC of a player, so you don't need it there.
- How it works: [P2P Hosting](https://github.com/notnightwolf/cleanopsT7/wiki/Full-Explanation-of-the-Ingame-User-Interface#p2p-hosting)

> **About your IP address:** in a P2P lobby, players are connected directly. When you host, players in your lobby could see your IP address with a mod menu or network tools. When you join, the host could. Someone could use it to knock you offline (DDoS), but that's rare. A VPN like [Mullvad](https://mullvad.net/) hides it.

### IP-Spoofing
- Hides your IP address from other players. It is always on.
- Hosts, players in lobbies you host, your party and friends could still see it with a mod menu or network tools.
- With the [Connectivity Filter](https://github.com/notnightwolf/cleanopsT7/wiki/Full-Explanation-of-the-Ingame-User-Interface#security) on **Everyone** the protection is limited. Keep it on **Friends**, or use **Block all**.

### Exploit Patching
- Blocks known exploits that crash your game, kick you or take over your PC.
- Asks you before a server can make your game download Workshop content.

### Automatic Cheater Removal
- Clean Ops has a list of confirmed cheaters. If one of them is in your public match, Clean Ops removes them.
- Players who use a fake Steam ID are removed too.

### Report System
- Report cheaters in the [Players tab](https://github.com/notnightwolf/cleanopsT7/wiki/Full-Explanation-of-the-Ingame-User-Interface#reporting-a-player) while you are in a match with them.
- Our team reviews the reports and decides who goes on the list.

### Session Browser
- Shows the running official servers and P2P lobbies with mode, map, country, players and ping.
- You can search, sort and filter the list, and join with one click.

### Join Approval
- Clean Ops asks you before a stranger joins your party or lobby.

### Stats Protection
- In P2P lobbies you see what changed in your stats after the match and decide if it's saved. This way a malicious host can't ruin your account.

### Performance Fixes
- Fixes FPS drops that the game causes by constantly checking your DLCs through Steam.
- Fixes a black screen at the start on PCs with more than 8 recording devices.

## Why This Patch Exists
Clean Ops was born out of frustration with the state of the Black Ops III Multiplayer: cheaters ruined the matches, and old exploits crashed games. The goal is simple: a fair and fun game that stays playable for years to come.

## Compatibility and Limitations
- **Game version:** Clean Ops only works with the current Steam version of Black Ops III, not with the Microsoft Store version, older versions or other clients like BOIII and T7x.
- **t7patch and similar patches:** don't use them together with Clean Ops. Clean Ops includes the security fixes of the original t7patch, and two patches that change the same parts of the game get in each other's way.
- **Retaliation:** a cheater who gets removed might crash the session for everyone. We can't always prevent that.
- **Connection:** public Multiplayer needs a connection to Clean Ops. If it is lost for more than a few minutes, public matches are locked until it is back. Zombies, Campaign and Custom Games still work.

## Preventing Misuse
Nobody can use Clean Ops to remove a player they don't like. Players can't change the list of cheaters, only our moderators can.

## Privacy
What Clean Ops processes, why, and for how long is explained in our [Privacy Policy](https://cleanops.dev/documents/gdpr.html).
