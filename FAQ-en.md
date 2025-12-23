# FAQ

This page collects frequently asked questions and solutions for iKit.

---

## Installation Issues

### "Cannot be opened because the developer cannot be verified"

**Cause**: iKit is not notarized by Apple.

**Solution**:

1. Open System Settings -> Privacy & Security
2. Find the message about iKit, click "Open Anyway"

Or use the terminal command:
```bash
xattr -cr /Applications/iKit.app
```

### iKit not appearing in context menu

**Cause**: Finder extension is not enabled.

**Solution**:

1. Open System Settings -> Privacy & Security -> Extensions -> Added Extensions
2. Find "iKit" and check "iKit Finder"
3. If iKit is not in the list, open the iKit app first

### Context menu still missing after enabling extension

**Possible causes**:

1. **Finder needs to restart**
   - Hold Option key, right-click Finder icon in Dock
   - Select "Relaunch"

2. **iKit is not running**
   - Make sure iKit is running (icon visible in menu bar)

3. **System cache issue**
   - Restart your Mac and try again

---

## Feature Issues

### Copied path shows garbled text when pasted

**Cause**: Possible encoding issue.

**Solution**:

- Confirm the target application supports UTF-8 encoding
- Try pasting into a plain text editor (e.g., TextEdit in plain text mode)

### File move failed

**Possible causes**:

1. **Insufficient permissions**
   - Target directory has no write permission
   - Source file has no read permission

2. **File is in use**
   - Close applications using the file

3. **Cross-volume move**
   - Moving across partitions/disks is actually copy+delete, may take longer

### Hash calculation results don't match

**Possible causes**:

1. **File was modified**
   - File content changed between calculations

2. **Different algorithms**
   - Confirm you're using the same hash algorithm

3. **Case sensitivity**
   - Hash values are case-insensitive, `abc123` equals `ABC123`

### Favorite directory/app shows in red

**Cause**: Directory was moved, renamed, or deleted; App was uninstalled.

**Solution**:

1. Open Preferences
2. Delete the invalid item
3. Add the correct path/app again

---

## Performance Issues

### Context menu opens slowly

**Possible causes**:

1. **Too many favorite directories/apps**
   - Reduce the number of items

2. **Network directories**
   - Network locations may cause delays due to network latency

**Recommendations**:
- Keep favorite directories and apps under 10 each
- Avoid adding network locations

### Hash calculation is slow for large files

**Explanation**: This is normal. Hash calculation requires reading the entire file.

**Reference speeds** (depends on disk speed):
- 1GB file: ~2-5 seconds
- 10GB file: ~20-50 seconds

---

## Configuration Issues

### How to backup configuration?

Configuration is stored at:
```
~/Library/Group Containers/group.com.ikit.app/
```

Copy this directory to backup.

### How to reset all settings?

1. Quit iKit
2. Delete the configuration directory:
   ```bash
   rm -rf ~/Library/Group\ Containers/group.com.ikit.app
   ```
3. Reopen iKit

### Does configuration sync with iCloud?

iCloud sync is not currently supported. To use the same configuration on multiple Macs, manually copy the configuration directory.

---

## Other Questions

### Does iKit collect any data?

**No.** iKit runs completely locally, doesn't connect to the internet, and doesn't collect any data.

### Which macOS versions are supported?

iKit supports macOS 13.0 (Ventura) and later.

### Will there be an iOS version?

No plans currently. iOS Files app doesn't support similar extension mechanisms.

### How to report issues or suggestions?

Please submit an Issue on GitHub:

[Submit Issue](https://github.com/xuzheyang/iKit-release/issues)

When submitting, please include:
- macOS version
- iKit version
- Problem description
- Steps to reproduce (if it's a bug)

---

## Didn't find your answer?

If the above content doesn't solve your problem, feel free to [submit an Issue](https://github.com/xuzheyang/iKit-release/issues). I'll respond as soon as possible.
