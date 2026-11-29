# Get the Lite DB

Lite DB is SkyBridge's offline model lookup database. Use the GitHub method for the latest published snapshot, or use the local method if you already have the database on this Windows PC.

## Download the latest snapshot from GitHub

The repository is public. Downloads require no GitHub account, token, or credentials file.

1. Open the [manifest commit history](https://github.com/Provarch/SkySorter-Suite/commits/main/_internal/_lite_db/lite_db_manifest.json) and copy the newest commit's full SHA. An agent can get the same SHA from the first result of the [public GitHub commits API](https://api.github.com/repos/Provarch/SkySorter-Suite/commits?sha=main&path=_internal%2F_lite_db%2Flite_db_manifest.json&per_page=1).
2. Download the manifest from the URL below, replacing the placeholders with the full commit SHA and `lite_db_manifest.json`. Use that same commit SHA for every volume named in the manifest's `files` list. Use a new destination folder so existing files stay separate. Volumes may reach the main branch before their manifest, so an unpinned URL can give you a mixed snapshot.

   ```text
   https://raw.githubusercontent.com/Provarch/SkySorter-Suite/<commit-sha>/_internal/_lite_db/<filename>
   ```

3. Check that each listed `lite_db_*.bin` exists and matches its manifest `size` in bytes and `sha`. The `sha` is the Git blob SHA-1 of the ASCII header `blob <size>`, followed by a NUL byte and the file bytes. If any check fails, report the affected file and leave the snapshot marked incomplete.
4. Report the saved folder, commit SHA, manifest `generated_utc` if present, and verified volume count.

## Use the Lite DB already installed by SkyBridge

1. On the Windows PC running SkyBridge, open `%LOCALAPPDATA%\Provarch\SkyBridge\modules\Lite_db\data` under the Windows user who runs SkyBridge.
2. If `active.json` exists, read its `snapshot` field. The active files are in `data\snapshots\<snapshot>`, relative to the Lite_db module folder. Keep the resolved path inside `data\snapshots`. If the pointer is missing, older installations may have `lite_db_*.bin` directly in `data`.
3. Report the folder in use. If the active pointer cannot be resolved or the files are missing, open **SkyBridge → Home → Lite_db → Check**, then choose **Download** when offered, or use the GitHub method above.

The local snapshot is what this PC has installed. To confirm whether it is current or to update SkyBridge's managed copy, use **Home → Lite_db → Check**. SkyBridge verifies and activates the update itself. Leave the managed files and pointer intact when taking a manual copy.

You can give this page to an agent and ask it to “download and verify the latest Lite DB from GitHub” or “find the Lite DB already installed by SkyBridge on this PC.”
