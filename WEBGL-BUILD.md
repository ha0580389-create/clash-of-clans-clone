# Original Unity WebGL build

This repository keeps the original Unity client in `Client/`, the original .NET server in `Server/`, and the database in `Database/`. This build job compiles the existing Unity scenes; it does not replace them with an HTML recreation.

## Build the original client

1. Activate a free Unity Personal license in Unity Hub.
2. Add these GitHub Actions secrets under **Settings → Secrets and variables → Actions**:
   - `UNITY_LICENSE`: the contents of the activated `.ulf` file
   - `UNITY_EMAIL`: the Unity account email
   - `UNITY_PASSWORD`: the Unity account password
3. Open **Actions → Build original Unity client for WebGL → Run workflow**.
4. When the job finishes, download the `original-unity-webgl` artifact.

The workflow uses the exact project version recorded in `Client/ProjectSettings/ProjectVersion.txt` (Unity 2023.2.1f1) and the scenes already enabled in `Client/ProjectSettings/EditorBuildSettings.asset`.

## Important: mobile support and browser networking

Unity 2023.2 documents its Web platform as unsupported on mobile devices. Some Android phones may run it, but this is not a dependable AppCreator24/WebView target and must be tested on the actual phone before release. See the [Unity 2023.2 browser compatibility notes](https://docs.unity3d.com/2023.2/Manual/webgl-browsercompatibility.html).

The existing client also connects to the original server over raw TCP and UDP. Browsers do not expose raw IP sockets to Unity Web builds, and Unity 2023.2 specifically states that `.NET System.Net` networking classes are unsupported there. See [Unity's Web networking documentation](https://docs.unity3d.com/2023.2/Manual/webgl-networking.html). The client/server transport must be adapted to WebSockets while preserving the original packet protocol and game logic before this build can be called playable.

## Build status

A successful WebGL compilation alone does **not** mean login, saving, multiplayer, battles, or chat will work. The WebSocket transport work has not been implemented yet.

No Unity source, scene, prefab, art, server, or database files are rewritten by the build workflow.
