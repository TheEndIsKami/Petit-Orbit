# Petit Orbit

**🇬🇧 English** | [🇻🇳 Tiếng Việt](README.vi.md)

**An in-game guide for Petit Planet** · Windows 11 x64 · English and Vietnamese

Find a neighbor’s favorite gifts, plan a flower cross, compare crop prices, or match a quiz picture to three possible answers without leaving the game.

[**Download Petit-Orbit.exe**](https://github.com/TheEndIsKami/Petit-Orbit/releases/latest/download/Petit-Orbit.exe) · [Release notes](https://github.com/TheEndIsKami/Petit-Orbit/releases/latest) · [Report a bug](https://github.com/TheEndIsKami/Petit-Orbit/issues)

Petit Orbit is an independent community project. It has no affiliation with the developers or operators of Petit Planet.

> [!WARNING]
> **Fishing assistance is off by default.** When enabled, Orbit can send mouse input to the game **even after you switch to another window**. Using third-party tools, especially automation, may lead to account restrictions or a ban.
>
> To stop quickly, bring the game to the foreground and press **Ctrl+Shift+P** to pause or **Ctrl+Shift+Q** to quit Orbit. Read [Risks and disclaimer](#risk) before enabling automation.

## Getting started

1. Download **Petit-Orbit.exe** from [GitHub Releases](https://github.com/TheEndIsKami/Petit-Orbit/releases/latest). Save it in a folder you can write to so Orbit can update itself.
2. Start Petit Planet in **windowed mode** and run Orbit as a standard user. You can decline the Fishing Helper installation if you only want to use the guides.
3. With the game in focus, hold **Alt** and click a toolbar icon. Click it again or press **Esc** to close the panel.
4. Press **Ctrl+7** to choose a language and select which icons appear. Orbit saves your preferences on this computer.

The toolbar initially shows **Explore, Neighbors, Flowers, and Market**. Even if you hide every icon, **Ctrl+7** still opens Settings.

## Shortcuts and features

Use these shortcuts with the game in the foreground.

| Default shortcut | Feature | What you can do |
| --- | --- | --- |
| **Ctrl+1** | Explore | Look up items, recipes, ingredients, islands, and redemption codes. |
| **Ctrl+2** | Neighbors | Check birthdays, friendship levels, favorite gifts, and dislikes. |
| **Ctrl+3** | Flowers | Pick a target color and see which flowers to cross at each step. |
| **Ctrl+4** | Market | Compare prices, filter by server, and browse Glenn’s Goods and trade listings. |
| **Ctrl+5** | Today | Track daily tasks and set timers. |
| **Ctrl+6** | Hunting | Look up creatures and track your collection. |
| **Ctrl+7** | Settings | Configure language, toolbar icons, text recognition, and fishing assistance. |
| **F9** | Orbit panel | Open or collapse the panel. |
| **F10** | YouTube Shorts | Open or close the player. |
| **↑ / ↓** | Switch videos | Go to the previous or next video while Shorts is open. |
| **Esc** | Close panel | Dismiss the current Orbit panel. |
| **F12** or **Ctrl+Shift+P** | Pause | Press again to resume. |
| **Ctrl+Shift+Q** | Quit | Exit Orbit. |

## In-game hints

### Talking to neighbors

When Orbit recognizes a neighbor’s name, it shows pictures of their favorite gifts and lists the types of items they like and dislike. When the heart bottle appears, Orbit reads the number on it and saves the latest reading for that neighbor on the current planet.

**Gray hearts** mean Orbit hasn’t read the friendship level yet. Talk to that neighbor and wait for the bottle to appear. You can review the last reading with **Ctrl+2**.

### Picture quiz

For **“Guess what it is!”**, Orbit reads the three choices and shows their pictures in the same order. Picture **1** corresponds to the top answer in the game.

A green border marks a close visual match. If no picture has a green border, compare the pictures yourself. **You choose the answer in the game.**

For both types of hints, enable **Windows OCR** in **Ctrl+7**, close the Orbit panel, and keep the game in focus. Hints may be missing if something covers the text or Orbit doesn’t recognize a name.

## Using the guides

- **Redemption codes** · Open **Ctrl+1 → Codes**. A red dot indicates codes you haven’t marked as claimed. **Copy** marks a code as claimed on the current planet. You still need to paste it into the game under **Settings → Account → Redemption Code**. If redemption fails, uncheck **Claimed** in Orbit.
- **Flower breeding** · Press **Ctrl+3**, select a species, then choose the color you want. Read the tree from top to bottom. Two branches leading to the same flower show which parents to cross.
- **Market** · Press **Ctrl+4**, choose your server, then click a crop to compare prices. Orbit uses WebView2 to read public listings from Gameta. To post a listing, use the Gameta link in the panel to open your browser. Saved prices remain available offline.
- **Language** · In **Auto** mode, Orbit takes up to five samples while the game is in focus, then keeps the selected language for the session. It defaults to English if detection is inconclusive. To switch immediately, open **Ctrl+7 → Orbit language**.

## Fishing assistance

Fishing assistance is available only in **Ctrl+7** and starts turned off. You cast the line. When Orbit detects a change in the fishing rod icon, it can press and hold the left mouse button to reel in.

**Fishing Helper** is an optional component that lets Orbit send input when the game runs with higher privileges. Windows asks for administrator approval when you install, update, or remove the Helper. Orbit itself runs as a standard user.

- The Helper installs in `Program Files` and registers a Windows task that runs at Orbit’s request.
- If you skipped installation, open **Ctrl+7** to install it later. When a new Helper is available, select **Update Helper** in the same panel.
- To keep automatic reeling off, uncheck **Fishing assistance**. If you no longer need the Helper, select **Remove Fishing Helper** before deleting the Orbit executable.

> [!IMPORTANT]
> **Switching windows does not stop automatic reeling.** Turn off fishing assistance or quit Orbit before entering passwords, making payments, leaving the computer unattended, or letting someone else use it.

<a id="risk"></a>

## Risks and disclaimer

### Game rules and account penalties

Orbit recognizes information displayed on your screen. Fishing assistance can also send mouse input to the game. These technical details do not imply that the game operator permits Orbit.

Read the current Petit Planet terms and announcements before using Orbit. Depending on the rules and how you use the tool, the operator may restrict account features, revoke rewards, or ban your account. **The project cannot guarantee that any version or configuration will prevent penalties.** If you are unwilling to accept this risk, stop using Orbit.

The game operator decides account penalties. Contact the game’s support team to appeal a decision. The Petit Orbit project cannot restore access to your account.

### Recognition errors and unintended actions

Game updates, resolution, display scaling, overlapping windows, and latency can lead to misread text, incorrect hints, or a mistimed reel. Automated actions may affect your progress or consume items you cannot recover.

After a game update or display change, watch the first few attempts. **Pause immediately** if you notice unexpected behavior. If shortcuts stop responding, quit Orbit from the Windows system tray. If necessary, use Task Manager to confirm that both Orbit and Fishing Helper have stopped.

### External data and third-party services

Market prices, code expiration dates, and guide entries may be out of date. Check the details in the game before trading or using valuable items.

Download Orbit only from [the project’s releases page](https://github.com/TheEndIsKami/Petit-Orbit/releases). Avoid repackaged copies, unofficial modifications, and claims of ban protection. Never give passwords, verification codes, login QR codes, or remote access to anyone claiming to provide support.

### Scope of responsibility

Petit Orbit is provided as is. The project cannot guarantee continuous availability, accurate recognition in every situation, or compatibility with every game update. It has no control over decisions by the game operator, posts by other users, or the operation of third-party services.

If you encounter an Orbit bug, [report it to the project](https://github.com/TheEndIsKami/Petit-Orbit/issues). This disclaimer preserves all rights and obligations that cannot be waived under applicable law.

## Privacy and updates

- **Screen recognition** · Orbit processes images locally and uses Windows OCR to read text. Selecting a language manually still allows dialogue recognition when OCR is enabled.
- **Local data** · Orbit stores settings and progress in `%LOCALAPPDATA%\PetitOrbit`. Shorts uses Chrome or Edge with a separate profile in `ShortsProfile`. This profile may contain signed-in sessions. Share only the download link with friends.
- **Online connections** · Orbit uses GitHub for updates, Gameta for online data, and YouTube for Shorts. Each service has its own terms and privacy policies.
- **Automatic updates** · Orbit checks at startup and every six hours. Before replacing the running executable and restarting, it verifies the Ed25519 signature on the update metadata and checks the executable’s SHA-256 hash. Copies in other folders stay unchanged.
- **Screenshots and recordings** · To include Orbit in recordings, enable overlay capture in **Ctrl+7**. Check the preview for personal information before sharing.

## Troubleshooting

| Problem | What to check |
| --- | --- |
| The toolbar is missing | Bring the game to the foreground, close any in-game menus, and check the icons enabled in **Ctrl+7**. |
| Hints don’t appear | Close the Orbit panel, check that Windows OCR is enabled, and keep the name or answer choices visible. |
| Shorts won’t open | Check your internet connection and make sure Chrome or Edge is available. |
| Orbit doesn’t reel in | Check the fishing toggle in **Ctrl+7**, the Helper status, and the fishing rod icon in the game. If the Helper cannot verify the game version, wait for a compatible update. |
| Orbit won’t update | Check that GitHub is accessible and you can write to the folder containing the running executable. |

When [filing a GitHub issue](https://github.com/TheEndIsKami/Petit-Orbit/issues/new), include the Orbit version, resolution, Windows display scaling, game language, and steps to reproduce the problem. **Anyone can read a public issue.** Hide your UID, character name, chats, and login details before sharing screenshots or logs.

## Sources

- [Gameta](https://gameta.gg/petit-planet/) · [Codes](https://gameta.gg/petit-planet/codes/) · [Flower breeding](https://gameta.gg/petit-planet/flowers/breeding/) · [Greenmarket](https://gameta.gg/petit-planet/greenmarket/)
- [GamesDB](https://gamesdb.gg/petit-planet/vi/) · Item illustrations

Game names, images, and trademarks belong to their respective owners.
