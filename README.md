# GameTuner

A small free Windows program that suggests better settings for your games, your screens and
your graphics driver, shows you every change first, and can put the old values back.

This page holds the download only. The source code is not published. (GitHub adds "Source
code" archives to every release by itself; they hold just the files of this page.)

![The list of changes, before anything is applied](images/home-review.png)

The pictures show made-up sample data.

## Download

1. Open the [latest release](../../releases/latest).
2. Download `GameTuner.zip` (the program and a short text file) or `GameTuner.exe` alone. The
   program is the same in both.
3. Unzip it to any folder and double-click `GameTuner.exe`. There is no installer.

## Windows will warn you: read this first

GameTuner is not code-signed, so Windows does not know who made it. Expect one or more of:

- The browser says the file is not commonly downloaded and asks whether to keep it.
- Windows shows a blue box, "Windows protected your PC". If you got the file from this page and
  trust the person who sent you here, click "More info", then "Run anyway".
- An antivirus program may flag it. That can be a false alarm, but do not take this page's word
  for it: check the checksum below, and leave the program alone if you are not sure.
- On Windows 11 with Smart App Control turned on, Windows may block it with no "Run anyway"
  button. There is no exception for a single program. Please do not turn that protection off
  just for GameTuner.

The warning means "unknown", not "checked and found safe". No antivirus result is published
here yet.

## Check the download

In PowerShell, in the folder with the download:

    Get-FileHash .\GameTuner.exe, .\GameTuner.zip -Algorithm SHA256

Compare with these values for version 1.1.0 (capital or small letters do not matter):

- `GameTuner.exe`, 548,352 bytes:
  `65d8108ea020c815ac017b2f0d7b73ecde535d7f4de113f098bce8760a9603e5`
- `GameTuner.zip`, 199,133 bytes:
  `432885fbecab026305303756f35eaab111e77d59ca03d22e8d7a8d9d456a24a7`

If a value differs, delete the file. A match shows that you have the file published here; it
does not show that the program is free of faults.

## What you need

- Windows 10 or Windows 11 with .NET Framework 4.8 (part of current Windows versions).
- A normal user account. Only installing a graphics driver asks for administrator rights.

## What it does

- Games: reads the settings file of a supported game, suggests values that fit your PC and
  writes the ones you tick.
- Screens: suggests brightness, contrast and refresh rate for where you sit. If you do not click
  "Keep these settings" within 15 seconds, the old values come back.
- Drivers: asks Windows Update for a newer driver when you click the check, and can install an
  NVIDIA driver that you downloaded from NVIDIA yourself. For AMD and Intel it opens the maker's
  page and lists the steps.

![Choosing games](images/games-choose.png)
![Review in the dark theme](images/games-review-dark.png)

Games in 1.1.0: Assetto Corsa, Black Desert, Clair Obscur: Expedition 33, Counter-Strike 2,
Deadlock, Dota 2, Fallout 4, Gothic 1 Remake, Hogwarts Legacy, League of Legends, Oblivion
Remastered, Path of Exile 2, Sandustry, Satisfactory, Sid Meier's Civilization VI, Skyrim
Special Edition, Starfield, The Sims 4.

## How it tries to keep you safe

- Nothing is changed until you have seen the list and clicked Apply.
- It notes the old value of each setting and keeps a backup next to each game settings file.
- It does not change a game's settings while that game runs.
- It sends no information about you or your PC to the author. It goes online only for the
  driver part: the check asks Windows Update, and before an install Windows checks online
  whether the driver's signature is still valid.

## Online games and anti-cheat

GameTuner edits settings files that the game keeps on your PC. It does not change the game's
program files, open the running game or read its memory, and it is not meant to give an
advantage over other players.

That is a description, not a promise. Game makers set their own rules and can change them.
No game maker or anti-cheat maker has reviewed, approved or endorsed GameTuner. If you are
unsure about an online game, leave it unticked and use the game's own settings menu.

The README.txt inside the 1.1.0 zip words this more strongly than it should ("nothing an
anti-cheat system checks"). The text on this page is the right one.

## Not tried yet

Please read this before you use it. Version 1.1.0 passed its own automatic tests, but:

- no real driver install with it is on record;
- no real screen adjustment with it is on record;
- PCs with AMD or Intel graphics, laptops and Windows 11 have not been tried.

It may have faults there. Start with one game, and leave the driver and screen parts alone if a
problem would be hard for you to fix.

## Undo and remove

- Undo one change: open the Undo page and click Undo beside it.
- Undo everything: click "Undo everything" on the same page. If you changed a setting yourself
  afterwards, GameTuner leaves your value alone and says so.
- Undo a graphics driver: use Windows System Restore. The Undo page names the restore point.
- By hand: each changed settings file has a backup beside it, with a name like
  `settings.ini.gametuner-20261220-101500.bak`. Close the game and copy it back.
- Remove GameTuner: open Help, then "Remove GameTuner", and choose to put your old settings
  back. Then delete `GameTuner.exe`. An installed graphics driver stays installed.

![The Undo page](images/undo.png)

## Something went wrong?

Open Help, click "Copy my PC info" and send the text to the person who gave you this link. It is
made to leave out user names and account numbers, but read it before you send it.

## Licence

Free to use, and free to share unchanged. No warranty. See [LICENSE.txt](LICENSE.txt).

## Trademarks

Game, company and product names are trademarks of their owners. They are used here only to say
what GameTuner works with. GameTuner is an independent project, not affiliated with, sponsored by
or endorsed by any of them, and not related to other products with a similar name.
