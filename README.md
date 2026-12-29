<p align="center"><a href="https://requeue-game.vercel.app"><img src="img/hero.webp" width="100%" alt="Requeue. All your PC games in one library"></a></p>

<p align="center"><a href="https://github.com/AhmedAbaza25/requeue/releases/latest/download/Loadout-setup.exe"><img src="img/download.svg" height="56" alt="Download for Windows"></a></p>

<p align="center"><b><a href="https://requeue-game.vercel.app">See the website</a></b> · <a href="https://github.com/AhmedAbaza25/requeue">Source code</a> · <a href="https://github.com/AhmedAbaza25/requeue/issues">Report a problem</a><br><sub>Version 0.3.17, updates itself to 0.3.18 · Free beta · Windows 10 or 11 · 10 MB · Linux is coming soon</sub></p>

Requeue was called Loadout until version 0.3.17. It is the same app. **The download still has the old name:** it installs Loadout 0.3.17, which then updates itself to Requeue 0.3.18.

The code lives in **[the Requeue repository](https://github.com/AhmedAbaza25/requeue)**, with 0.3.18 in its branch [store-package](https://github.com/AhmedAbaza25/requeue/tree/store-package) for now. This one stays for the updates that an installed app fetches, so it keeps its old name.

## New in 0.3.18

- Loadout is now called Requeue: a new name and logo, and everything of yours as it was
- Finished: every game you completed on one shelf, with a picture and a line from you
- How long a game is, and whether there is time left before it leaves Game Pass
- A word before you buy a game you already have, and a card for each drive
- TV mode: your games over the whole screen, with a controller
- Buy now or wait: every price is held against the lowest it has ever been
- An hour for a game you never opened, and a welcome when you come back to one
- One library on two PCs, through a folder you own
- Requeue with a controller, in the normal window
- Store health in Settings says what was read and what needs you
- Free games from Steam, GOG, Epic, itch.io and more, each with the day it ends
- Move your whole library to a new PC in one file
- A slim bar in your colour when an update is here, and a short show of what is new after it
- Player cards: your year ends in a card of its own, and it stays on your profile

## Install

1. Download the file and open it.
2. Press **Install**. If the app is already on the PC the button says **Update**, and your library, ratings and settings stay.

After that Requeue updates itself. You can turn that off in Settings, Updates.

## Check your file

Before you open the file, compare its SHA-256 with this one:

```text
be7f1f8b7a6bcef8cac416f25b067ed7e48e2086e85bd259f2c31cf96a0a6304
```

In PowerShell, in the folder of the file: `Get-FileHash .\Loadout-setup.exe`

## Code signing policy

The setup file is not signed yet, so Windows may show “unknown publisher”. We are preparing a Microsoft Store version. [The policy](https://github.com/AhmedAbaza25/requeue/blob/main/docs/code-signing.md) says who approves a version and how it is built, and [the privacy page](https://github.com/AhmedAbaza25/requeue/blob/main/docs/privacy.md) says what Requeue sends and where.

## Your data

Your library stays on your PC. There is no Requeue account, no server of ours and no analytics in the app, and Requeue never sees your store passwords. [The code is open](https://github.com/AhmedAbaza25/requeue), so you can check.

## What is in it

<p align="center">
<img src="img/lib.webp" width="49%" alt="Every launcher, one library: covers from all your launchers side by side">
<img src="img/plan.webp" width="49%" alt="What to play today: a suggestion by mood and by how long you have">
<img src="img/year.webp" width="49%" alt="Your year in games: a quiz about your year and a card to share">
<img src="img/gem.webp" width="49%" alt="Finish something, open a stone: a rough rock beside the gem inside it">
<img src="img/runs.webp" width="49%" alt="Will it run on your PC: quality, resolution and frame rate to aim for">
<img src="img/desk.webp" width="49%" alt="Your games on the desktop: a widget with a row of covers and the time of the open game">
</p>

<sub>Game covers, store names and the characters in profile pictures belong to their owners, who did not make or approve Requeue.</sub>
