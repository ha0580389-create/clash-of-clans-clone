# Clash Dark — WebView edition

A mobile-first browser adaptation entry point for the Unity project in this repository.

## Open the web game

After GitHub Pages finishes deploying, open:

https://ha0580389-create.github.io/clash-of-clans-clone/

This URL can be used as the WebView URL in AppCreator24.

## Enable Pages once, if the first workflow cannot deploy

In the repository, open **Settings → Pages → Build and deployment** and choose **GitHub Actions** as the source. Then open **Actions** and re-run **Publish Clash Dark WebView**.

## What this web edition includes

- Arabic, mobile-first village screen and resource bar.
- Building placement and upgrades.
- Passive resource production and collection.
- Troop training and a simple battle loop.
- Local progress save in the browser/WebView using localStorage.
- Reuses art and sound files already stored in `Client/Assets`.

## Important technical boundary

This is a browser-playable adaptation, not a conversion of the Unity runtime. It does not connect to the original .NET TCP/UDP server or MySQL database yet. The original Unity client, server and database remain in their existing folders and are not overwritten by this web edition. Multiplayer, account sync, live chat, clans, wars and the original battle engine need a separate HTTP/WebSocket API layer before they can be enabled in WebView.

The repository's existing MIT license is retained. The web edition uses assets from the repository's existing `Client/Assets` directory.
