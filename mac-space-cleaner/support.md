# Mac Space Cleaner support

For help with Mac Space Cleaner or a question about privacy, email **[hello@skepticflow.com](mailto:hello@skepticflow.com)**. No GitHub account is needed. The app version and build from **Settings → About**, your macOS version, and a short description of what happened are usually enough. You can leave out filenames, folder paths, screenshots and attachments.

Mac Space Cleaner helps you review storage and reclaim disk space. Available actions depend on the installed build and its macOS permissions. The early Store build 48 was distributed for testing as Folder Cairn and supports inspection and snapshots.

## Scan a folder or compare scans

1. Open Mac Space Cleaner from the menu bar and choose **Storage Explorer**.
2. Choose the folder or volume you want to inspect. The scan measures storage without changing the selected files.
3. To keep a measurement, open **Storage Trends** and choose **Save Snapshot**. For a comparison, select the same location again and complete another scan.

To change how long snapshots are kept, open **Settings → General → Local history**. The default is 30 days, with 7 and 90 days also available.

## Clean a selected cache

Builds with **SwiftPM manifest cache** can reclaim space used by Swift Package Manager’s cached package descriptions. SwiftPM can rebuild the entries when it next evaluates those packages.

1. Choose **Choose Cache Folder…** and select the `manifests` folder at `~/Library/Caches/org.swift.swiftpm/manifests`. The app checks whether the selected database is recognized and idle.
2. Choose **Clean Selected Cache**, review the estimate, and confirm. Cleanup History shows the result and the measured change in free space. If SwiftPM is busy, wait until the build finishes and choose **Check Again**.
3. For unattended cleanup, turn on **Automatically clean this cache daily**. The app uses the saved permission while its menu-bar process is running. Switch the option off to stop future runs. Choose **Forget Selection** to clear the saved folder permission.

## Remove saved data

### Remove snapshots and keep your settings

1. Quit Mac Space Cleaner from its menu bar menu.
2. In Finder, choose **Go → Go to Folder** and paste the snapshot folder path below.

   `~/Library/Containers/com.vdsnuff.folder-cairn/Data/Library/Application Support/com.vdsnuff.mac-space-cleaner.storage/`

3. Move **only** `snapshots-v1.json` to the Trash. If the folder or file is absent, there is no snapshot file there to remove.

### Reset all local Mac Space Cleaner data, including settings

Quit the app. In Finder, use **Go → Go to Folder** to open `~/Library/Containers/`. Find the container at `~/Library/Containers/com.vdsnuff.folder-cairn` (Finder may display its app name). Move only that container to the Trash.

These steps apply to the Store edition. Files in the folders you scanned stay in place. Items you move to the Trash can be recovered until you remove them from the Trash. Previous backups follow your backup settings. [Mac Space Cleaner privacy policy](privacy.md)
