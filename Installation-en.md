# Installation Guide

This page explains how to download, install, and enable iKit.

## Download

Download the latest `.dmg` or `.zip` package from the [Releases](https://github.com/xuzheyang/iKit-release/releases) page.

## Installation Steps

### 1. Install the App

**DMG Package:**
1. Double-click to open the downloaded `.dmg` file
2. Drag `iKit.app` to the Applications folder
3. Eject the DMG disk image

**ZIP Package:**
1. Double-click to extract the `.zip` file
2. Move `iKit.app` to the Applications folder

### 2. First Launch

Since iKit is not notarized by Apple, you may see a "cannot be opened" message on first launch:

**Solution:**

1. Open System Settings → Privacy & Security
2. Scroll down to find the message about iKit
3. Click "Open Anyway"

Or use the terminal command to remove the quarantine attribute:

```bash
xattr -cr /Applications/iKit.app
```

### 3. Enable Finder Extension

This is the most crucial step! iKit's context menu features require the Finder extension to be enabled.

1. Open System Settings
2. Go to Privacy & Security → Extensions → Added Extensions
3. Find "iKit" and check "iKit Finder"

**Note:** If you don't see iKit in the list, make sure you've opened the iKit app at least once.

### 4. Verify Installation

1. Open Finder and navigate to any folder
2. Right-click on any file or folder
3. If you see iKit menu items, the installation was successful

## Menu Bar Icon

After successful installation, iKit will display an icon in the menu bar. Click it to:

- Open Preferences
- Quick access to features
- Quit the app

## Launch at Login

To have iKit start automatically at login:

1. Click the iKit icon in the menu bar
2. Select "Preferences"
3. In the "General" tab, check "Launch at Login"

## Uninstall

To uninstall iKit:

1. Quit iKit (click menu bar icon → Quit)
2. Move `/Applications/iKit.app` to Trash
3. Optional: Delete configuration files
   ```bash
   rm -rf ~/Library/Group\ Containers/group.com.ikit.app
   rm -rf ~/Library/Containers/com.ikit.app
   rm -rf ~/Library/Containers/com.ikit.app.FinderSync
   ```

## Next Steps

After installation, check [[Features-en|Features]] to learn about iKit's capabilities.
