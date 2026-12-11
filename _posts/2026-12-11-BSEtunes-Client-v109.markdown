---
layout: default
title:  "BSEtunes .NET Client v1.0.9"
date:   2026-12-11 14:30:12 +0200
description: The new version adds a Windows client and updates playback and platform support.
image: /assets/images/content/bsetunes_client/2026-12-11-BSEtunes-client-v109/IMG_7397.PNG
---

# {{ page.title}}

{{page.description}}

![Append To](/assets/images/content/bsetunes_client/2026-12-11-BSEtunes-client-v109/IMG_7397.PNG)

## What's new in version 1.0.9

- Added a WinUI client with album browsing, playback controls, selection-state handling, and sideloading documentation.
- Upgraded the solution to .NET 10.
- Improved random playback across the MAUI and WinUI clients.
- Updated media management and replaced the web-service integration.
- Refined iOS configuration and album/playlist UI behavior.
- Updated localized resources and project configuration.


This clients are one part of the full BSE stack, which includes:
- the **BSEadmin** tool for managing music content, and
- the **BSEtunes Web API** backend for streaming and data access.
- the **BSE.Identity** user management application
- the **BSEtunes MAUI** client for ios and android
- the **BSEtunes WinUI** client for windows


## Important!!

Due to copyright restrictions on the streamed music files, server load, and potentially limited bandwidth during server operation, a connection without a login is not possible. Therefore, you need a user account to connect to our server.

- You are not able to register yourself as a user via the app, your will be invited.
- A registration can only be done by the operator of the BSEtunes server.

## Questions??
If you have questions, [here's]({{site.repositories.bsetunes_maui}}) the source code. 

## Downloads

#### Windows Devices

<a href="https://github.com/uwe-e/BSE.Tunes.Client/releases/download/v1.0.9/BSE.Tunes.WinUI.Client_1.0.2.0_x64.msix">click to download it to a Windows device</a>

<a href="https://github.com/uwe-e/BSE.Tunes.Client/blob/develop/docs/BSE.Tunes.WinUI.Client/sideloading.md">here</a> you will find instructions on how to install the app on windows.

#### IOS Devices
Registered users can install an adhoc distribution version of the app.

<a href="itms-services://?action=download-manifest&url=https://github.com/uwe-e/BSE.Tunes.Client/releases/download/v1.0.9/manifest.plist">click to install it on an Apple device</a>

#### Android Devices

<a href="https://github.com/uwe-e/BSE.Tunes.Client/releases/download/v1.0.9/com.bsetunes.bse.tunes.maui.client.apk">click to install it on an Android device</a>