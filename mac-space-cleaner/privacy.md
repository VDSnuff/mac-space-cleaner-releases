# Mac Space Cleaner privacy policy

Effective December 2, 2026

This policy covers Mac Space Cleaner on the Mac App Store, including its early builds under the name Folder Cairn. The app processes storage information on your Mac. The app has no accounts, analytics, advertising or tracking. It does not send your scan results, snapshots or preferences to the developer or anyone else.

## When you scan

You choose a folder or mounted volume in the macOS picker. Scanning measures the files you select. Earlier inspector builds release read-only access at the end of each scan. A cleanup feature that asks to remember a folder may retain a macOS permission bookmark locally for later access to that folder.

A storage scan measures allocated space from names, paths, file types and filesystem metadata. The detailed file and folder listing stays in memory during use.

## When you check for duplicate files

If you choose **Verify Duplicates**, the app can ask you to select the same location again. It temporarily reads the contents of candidate files to verify exact matches on your Mac. File contents and the verification results stay on your Mac, and the app releases the read access when verification ends.

## When you save a snapshot

Selecting **Save Snapshot** in Storage Trends writes a record inside the app’s local container. It saves the following details.

- The full path of the folder or volume you selected, its volume UUID, and the selected folder’s filesystem identifier and creation date. These let Mac Space Cleaner recognize the same location in a later scan. The path can include your account or project name.
- A snapshot identifier, the measurement time, total allocated space, and available volume space when the system reports it.
- A scan completeness flag and size totals for documents, media, archives and other files. Complete scans can also save names and size measurements for up to 32 immediate subfolders. Snapshots omit individual filenames.

Display and retention preferences also stay on your Mac. Mac Space Cleaner keeps snapshots for **30 days by default**. In **Settings → General → Local history**, you can choose 7, 30 or 90 days. History is limited to the newest 512 snapshots across all locations. The app prunes old records when it accesses history, including at launch, when saving or when you change retention. If the app is closed, pruning waits until its next use. [How to remove saved data](support.md#remove-saved-data)

## Cleanup and schedules

Where your build offers cleanup, it checks file metadata and eligibility locally. Cleanup results can record the category, affected location, time, outcome and space measurements on your Mac. An optional automatic cleanup uses the schedule and permissions you configure. Review the controls and history in your installed build.

## When you compare with Apple Intelligence

On supported Macs, you can ask Apple Intelligence to compare the storage summary. Mac Space Cleaner sends aggregate categories and size changes to Apple’s on-device model. It does not include filenames, folder names, paths or file contents in the prompt.

## When you ask for help

Privacy and support links open GitHub in your browser. GitHub handles those visits under its own policy. If you email support, your mail provider sends the address, message and any attachments you choose to include. We use them to respond to your request. You can ask us to delete your support correspondence by emailing the same address. [GitHub privacy statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement) · [Email hello@skepticflow.com](mailto:hello@skepticflow.com)
