---
layout: default
title:  "BSEtunes .NET Client v1.0.9"
date:   2026-12-11 14:30:12 +0200
description: This release brings a substantial update to BSE Tunes, including a new Windows client, improved music discovery and playback, and an upgrade to .NET 10.
image: /assets/images/content/bsetunes_client/2026-12-11-BSEtunes-client-v109/IMG_7397.PNG
---

# {{ page.title}}

{{page.description}}

![Append To](/assets/images/content/bsetunes_client/2026-12-11-BSEtunes-client-v109/IMG_7397.PNG)

## What’s new

### Windows client

- Added a WinUI client with album and playlist browsing, search suggestions, and track search.
- Added playlist creation, deletion, reordering, and context-menu actions.
- Improved navigation, incremental loading, and album search.
- Added instructions and screenshots for sideloading the Windows app.

### Playback and music discovery

- Improved random playback, including the ability to filter playback by genre.
- Refined track selection and playlist assignment during playback.
- Added and improved album genre filtering.
- Updated the player bar and playback controls.

### Services and data handling

- Reworked data-service integration and paging for albums and playlist entries.
- Improved album pagination, track-count handling, caching, and file prefetching.
- Expanded shared media services to support the Windows client.

### Platform and interface updates

- Upgraded the application and dependencies to .NET 10.
- Refined responsive layouts and album and playlist views.
- Set dark mode as the default theme.
- Updated iOS configuration and localized resources.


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