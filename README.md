
# Playwire Unity Sample App

This guide explains how to export and configure the Playwire Unity Sample App in Android Studio or Xcode. The app imports [Playwire Unity Package](https://github.com/intergi/playwire-unity-package) and loads ads using the plugin.

## Playwire Package

The Playwire plugin is installed with the Unity Package Manager (see `Packages/manifest.json`). The Google Ad Manager app IDs are set in **Edit \> Project Settings \> Playwire**.

## Android Export

1. In Unity, go to **File \> Build Profiles**.  
2. Select **Android** and click **Switch Platform** (if not already selected).  
3. Ensure the **Export Project** checkbox is **checked**.  
4. Click **Export** and choose a destination folder.  
5. Open the exported folder in **Android Studio**.

## iOS Export

1. In Unity, go to **File \> Build Profiles**.  
2. Select **iOS** and click **Switch Platform** (if not already selected).  
3. Click **Build** and choose a destination folder.  
4. In the output folder, double-click **Unity-iPhone.xcodeproj** to open Xcode. The Playwire iOS SDK is added with Swift Package Manager.
