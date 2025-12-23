# Features

iKit provides various useful features through the Finder context menu to make file operations more efficient.

## Table of Contents

- [Copy Path](#copy-path)
- [Copy to / Move to](#copy-to--move-to)
- [Create Folder with Filename](#create-folder-with-filename)
- [Hash Calculation](#hash-calculation)
- [Favorite Directories](#favorite-directories)
- [Favorite Apps](#favorite-apps)
- [New File](#new-file)

---

## Copy Path

Quickly copy file or folder path information to clipboard.

### Available Options

| Type | Description | Example |
|------|-------------|---------|
| **Filename** | Copy filename only (with extension) | `document.pdf` |
| **File Path** | Copy complete file path | `/Users/xxx/Documents/document.pdf` |
| **Directory Path** | Copy directory path containing the file | `/Users/xxx/Documents` |

### How to Use

1. Right-click on a file or folder in Finder
2. Select "Copy Path"
3. Choose the type you need

### Multiple Selection

When multiple files are selected, all paths will be copied to clipboard separated by newlines.

---

## Copy to / Move to

Quickly copy or move files to preset directories.

### Features

- **Copy to**: Copy selected files to target directory
- **Move to**: Move selected files to target directory (removed from original location)

### How to Use

1. Select one or more files
2. Right-click and select "Copy to" or "Move to"
3. Choose target directory, or click "Choose Directory..." to specify manually

### Configure Directories

Add, remove, or reorder directories in [[Settings-en|Preferences]] under "Favorite Directories".

---

## Create Folder with Filename

Create a folder with the same name as the selected file and move the file into it.

### Use Cases

- Organize downloaded files
- Create dedicated folders for individual files
- Batch organize scattered files

### How to Use

1. Select one or more files
2. Right-click and select "Create Folder with Filename"

### Example

**Before:**
```
Downloads/
├── Report.docx
├── Design.psd
└── Data.xlsx
```

**After:**
```
Downloads/
├── Report/
│   └── Report.docx
├── Design/
│   └── Design.psd
└── Data/
    └── Data.xlsx
```

---

## Hash Calculation

Calculate file hash values for verifying file integrity or generating checksums.

### Supported Algorithms

| Algorithm | Output Length | Description |
|-----------|---------------|-------------|
| MD5 | 32 characters | Fast but less secure |
| SHA1 | 40 characters | More secure than MD5 |
| SHA256 | 64 characters | Recommended, high security |
| SHA384 | 96 characters | Higher security |
| SHA512 | 128 characters | Highest security |

### How to Use

1. Right-click on a file
2. Select "Hash Calculation"
3. Choose the desired algorithm

### Result Window

After calculation, a result window shows:

- Filename and path
- Algorithm used
- Hash value (one-click copy)

### Verify Hash Files

If a hash verification file exists in the same directory (e.g., `.md5`, `.sha256`), iKit can automatically read and compare to verify file integrity.

---

## Favorite Directories

One-click navigation to preset folders.

### Use Cases

- Quickly open project directories
- Jump to frequently used work folders
- Avoid clicking through Finder hierarchy

### How to Use

1. Right-click anywhere in Finder
2. Select "Favorite Directories"
3. Click the directory you want to open

### Configuration

In [[Settings-en|Preferences]] under "Favorite Directories":

- Click "+" to add new directory
- Drag to reorder
- Click "-" to delete
- Set whether to show in main menu

---

## Favorite Apps

Quickly open files with specified applications.

### Use Cases

- Open code files with VS Code
- Open images with Photoshop
- Open videos with specific player

### How to Use

1. Select a file
2. Right-click and select "Favorite Apps"
3. Choose the app to use

### Configuration

In [[Settings-en|Preferences]] under "Favorite Apps":

- Click "+" to add app
- Select from application list
- Drag to reorder

---

## New File

Quickly create blank files in current directory.

### Default Templates

iKit includes common file types:

- Text file (.txt)
- Markdown (.md)
- Python (.py)
- JavaScript (.js)
- HTML (.html)
- CSS (.css)
- JSON (.json)
- More...

### How to Use

1. Right-click in Finder empty space or on a folder
2. Select "New File"
3. Choose file type

New file will be created as "Untitled.extension" in current directory.

### Custom Templates

You can add custom file templates:

1. Open [[Settings-en|Preferences]] → "New File"
2. Click "+" to add template
3. Set filename, extension, default content

---

## Menu Display Settings

Each feature can be individually configured for enable status and display position:

- **Enable/Disable**: Control whether feature appears in context menu
- **Main menu/Submenu**: Control whether to display directly or in "iKit" submenu

See [[Settings-en|Preferences]] for detailed configuration.
