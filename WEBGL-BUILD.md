# Build the original Unity client

This repository retains the original Unity client in `Client/`, original .NET server in `Server/`, and database in `Database/`. No HTML recreation replaces the original scenes, sprites, prefabs, or scripts.

## Before running the WebGL build: activate Unity Personal once

The current GameCI workflow requires a real Unity license file. The GitHub secret named `UNITY_LICENSE` must contain the full text of a valid `.ulf` file; simply creating a secret with that name is not enough.

On a Windows computer with Unity Hub:

1. Install/open Unity Hub and sign in to the Unity account whose email/password you stored in GitHub.
2. Open **Unity Hub → Settings/Preferences → Licenses → Add → Get a free Personal license** and finish activation.
3. Confirm this file exists: `C:\ProgramData\Unity\Unity_lic.ulf`.
4. Open the `.ulf` file in a text editor and copy its entire contents.
5. In GitHub, open **Settings → Secrets and variables → Actions**, edit the existing `UNITY_LICENSE` secret, and replace its value with the full file contents. Keep `UNITY_EMAIL` and `UNITY_PASSWORD` as your Unity account credentials.

Do not send the license contents or password in chat, issues, or repository files. Unity Personal activation is performed through Unity Hub; the old GameCI activation-file action has been retired.

## Run the original project build

Open **Actions → Build original Unity client for WebGL → Run workflow**. It uses the Unity version recorded in `Client/ProjectSettings/ProjectVersion.txt` (2023.2.1f1) and the enabled original `Start` and `Game` scenes. On success, GitHub uploads an artifact called `original-unity-webgl`.

## Important limitations

A successful WebGL build does not yet mean the online game is playable. The existing game uses raw TCP and UDP sockets between the Unity client and .NET server. Unity Web does not support .NET `System.Net` sockets; that transport must be ported to WebSockets on both client and server while retaining the existing packet and game logic.

Also, Unity 2023.2 does not officially support Web builds on mobile browsers. The final WebView target must be tested on the actual Android devices; a native Android build may be the more reliable option if mobile WebGL fails.

The existing original client, scenes, assets, server, and database have not been replaced.
