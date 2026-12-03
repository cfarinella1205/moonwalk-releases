# Moonwalk

A client for Minecraft Bedrock Edition on Windows: a HUD you can drag anywhere, themes, full
keyboard access, profiles, and a Clips page that finds your best moments in your own recordings
and cuts them into shorts for phones.

This repository holds releases only. The source is not public.

## Download

Get the latest **Moonwalk-vX.Y.Z.zip** from [Releases](../../releases). Extract it into a folder
of its own, open `Moonwalk.exe` and press **Launch Minecraft**. `READ ME.txt` in the zip says the
rest.

The files are not code-signed, so Windows SmartScreen may warn you: press **More info**, then
**Run anyway**.

## Only from here

Official builds are made by GitHub Actions and posted here, nowhere else. A copy from a Discord
link, a video description or a mirror may have been changed. Don't run it.

Each release lists SHA-256 checksums in `SHA256SUMS.txt`. In PowerShell:

```
Get-FileHash Moonwalk.exe -Algorithm SHA256
```

The result must match its line in `SHA256SUMS.txt` exactly.

## What it does not do

- No cheats: nothing that gives an advantage over other players.
- No network connections from the client in the game. It does not phone home or collect anything.
- It never records. Clip notes say what happened while you played and stay on your computer.

Servers make their own rules, and some forbid modules Moonwalk has. Those are marked with a
warning in the menu and start switched off.

## Legal

Copyright (c) 2026 Carson Farinella. All rights reserved. Official releases may be downloaded and
used for personal play. Not affiliated with, endorsed by, or associated with Mojang Studios or
Microsoft. Minecraft is a trademark of Mojang Studios.
