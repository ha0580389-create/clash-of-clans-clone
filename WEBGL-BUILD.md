# Original Unity WebGL build

The original Unity client, scenes, sprites, prefabs, and scripts remain in `Client/`. The original .NET server and MySQL database remain in `Server/` and `Database/`. This workflow builds the existing Unity project; it does not create an HTML imitation.

## One-time Unity Personal license setup

The GitHub secret named `UNITY_LICENSE` must contain the contents of a valid Unity `.ulf` license file. A secret with the right name but an arbitrary value will not work.

1. Open **Actions → Get Unity Personal license activation file** and open its latest run.
2. Download the `Unity-Activation-Request` artifact. Inside it is a `.alf` file.
3. On the Unity license activation page, upload that `.alf` file and choose the Personal license option. Download the resulting `.ulf` license file.
4. Open the `.ulf` file as text and copy its complete contents into the existing GitHub repository secret `UNITY_LICENSE` (edit the secret; do not create a new duplicate).
5. Keep `UNITY_EMAIL` and `UNITY_PASSWORD` as the Unity account email and password secrets.

Never put license contents or passwords in repository files, issues, or chat messages.

## Build the original Unity client

After the valid license is set, open **Actions → Build original Unity client for WebGL → Run workflow**. The workflow uses Unity `2023.2.1f1` and the enabled `Start` and `Game` scenes from the original project. The resulting artifact is named `original-unity-webgl`.

## Critical limitations before calling it playable

Unity 2023.2 does not officially support Web builds on mobile browsers. In addition, the original game client and .NET server use raw TCP and UDP sockets. Unity Web does not support .NET `System.Net` sockets; the multiplayer transport must be ported to WebSockets (and the matching server protocol) before login, player saves, battles, chat, clans, or multiplayer can work in a browser.

Therefore, a successful WebGL build is only the first milestone. Test on the intended Android phone before deciding whether WebView is viable. The source files, scenes, prefabs, art, and original server are not replaced by this workflow.
