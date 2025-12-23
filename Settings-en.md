# Preferences

This page describes all options in iKit Preferences.

## Opening Preferences

1. Click the iKit icon in the menu bar
2. Select "Preferences"

<!-- Screenshot needed: Menu bar icon dropdown -->

---

## General Settings

<!-- Screenshot needed: General settings interface -->

### Permissions

iKit requires the following permissions to work properly:

| Permission | Purpose | Required |
|------------|---------|----------|
| Finder Extension | Display context menu | Yes |
| File Access | Read/write files, perform operations | Yes |

If permissions are not granted, click the corresponding button to open System Settings.

### Appearance

- **Use Submenu**: When enabled, all iKit features are grouped under an "iKit" submenu; when disabled, they appear directly in the context menu

### Launch Options

- **Launch at Login**: iKit will start automatically at login
- **Show Menu Bar Icon**: Control whether to show iKit icon in the menu bar

---

## New File

Manage file templates for the "New File" feature.

<!-- Screenshot needed: New File settings interface -->

### Template List

Displays all available file templates, including:

- Template name
- File extension
- Enabled status
- Main menu display setting

### Adding Templates

1. Click the "+" button at the bottom left
2. Fill in template information:
   - **Name**: Display name in the menu
   - **Extension**: File extension (e.g., txt, md, py)
   - **Default Content**: Initial content for new files (can be empty)

### Editing Templates

1. Select a template in the list
2. Modify information in the right panel
3. Changes are saved automatically

### Deleting Templates

1. Select the template to delete
2. Click the "-" button at the bottom left

### Reordering

Drag template items to adjust their order in the menu.

---

## Favorite Directories

Configure the directory list used by "Favorite Directories" and "Copy to/Move to" features.

<!-- Screenshot needed: Favorite Directories settings interface -->

### Directory List

Displays all added favorite directories:

- Directory path
- Enabled status
- Main menu display setting

### Adding Directories

1. Click the "+" button
2. Select a directory in the file picker
3. Confirm to add

### Deleting Directories

1. Select the directory to delete
2. Click the "-" button

### Display Settings

For each directory, you can set:

- **Enable**: Whether to show in the menu
- **Main Menu Display**: When enabled, appears directly in context menu; when disabled, appears in submenu

---

## File Operations

Configure various file operation features.

<!-- Screenshot needed: File Operations settings interface -->

### Copy Path

Control options for the "Copy Path" feature:

| Option | Description |
|--------|-------------|
| Copy Filename | Copy filename (with extension) |
| Copy File Path | Copy complete file path |
| Copy Directory Path | Copy directory path containing the file |

### Copy to / Move to

- **Enable Copy to**: Enable the "Copy to" feature
- **Enable Move to**: Enable the "Move to" feature
- **Show "Choose Directory"**: Whether to show the option to manually select a directory

### Create Folder with Filename

- **Enable**: Enable this feature

### Hash Calculation

Control supported algorithms for the "Hash Calculation" feature:

| Algorithm | Description |
|-----------|-------------|
| MD5 | 32-character hash |
| SHA1 | 40-character hash |
| SHA256 | 64-character hash (Recommended) |
| SHA384 | 96-character hash |
| SHA512 | 128-character hash |

You can enable/disable each algorithm. Disabled algorithms won't appear in the menu.

---

## Favorite Apps

Configure the application list for the "Favorite Apps" feature.

<!-- Screenshot needed: Favorite Apps settings interface -->

### Application List

Displays all added favorite applications:

- App icon
- App name
- Enabled status
- Main menu display setting

### Adding Applications

1. Click the "+" button
2. Select from the application list
3. Or click "Choose Other..." to manually select an .app file

### Deleting Applications

1. Select the application to delete
2. Click the "-" button

### Reordering

Drag application items to adjust their order in the menu.

---

## About

Displays iKit version information and related links.

<!-- Screenshot needed: About interface -->

- **Version**: Currently installed iKit version
- **Check for Updates**: Check for new versions
- **GitHub**: Open project homepage
- **Report Issue**: Submit an Issue

---

## Configuration File Location

iKit configuration is stored at:

```
~/Library/Group Containers/group.com.ikit.app/
```

To backup or migrate configuration, copy this directory.

> **Note**: Manually modifying configuration files may cause issues. It's recommended to use the Preferences interface.
