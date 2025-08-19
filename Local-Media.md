
# Local Media


## Folders tab/screen

This serves as the dedicated local media screen.

Folders can be toggled between tree (preserve hierarchy), and list view (flat hierarchy)

<br>

## Scanning for songs

The local song scanner can be accessed from the top of the home screen, or through `Settings -> Library and content -> Local media`. Here, you can configure how OuterTune will discover songs on your device.

<img src="https://github.com/OuterTune/OuterTune/blob/dev/assets/wiki/local_settings.png" alt="Local scanner settings" height="400">

### Scan locations

If this is your first time using the app, you will need to configure folders to scan for songs. In the dialog, you can toggle between inclusion and exclusion (blacklist) mode. You can blacklist folders within included scan paths, but not include scan paths in blacklisted folders.

### Scanning manually

Click the scan button to scan for songs. Additionally, you can configure the manual scanner checkboxes. 

There are two scan types, "quick scan" and "full rescan". Enabling rescan will reload metadata for all songs, whereas disabling it will perform much faster "quick scan" (but the metadata of existing songs will not be updated).

A additional checkbox is available to enable linking local songs with artists on YouTube music. Please note that the accuracy of this features is dependent on YouTube search and the song's provided metadata tags. Not all artists may be available on YouTube Music and/or artists with similar names may not be correctly identified. We recommend to avoid using this feature unless you if you really need it. This feature may use significant resources and/or take a long time to process depending on your library size.

### Scan automatically

This periodically scans for songs. Automatic scanner is disabled by default. This will always run a "quick scan", but YouTube Music artist linking will be enabled depending on the checkbox. 

### Scanner senstivity and Strict file names

Configures what criteria the local scanner will use to differentiate between songs. Below are some common use cases:
- Same song titles, different artists Ex. `"Bad Habits" by Ed Sheeran` and `"Bad Habits" by Bring Me The Horizon & Ed Sheeran` get registered as the same song:
    - Change scanner sensitivity to "Match title and artists", the scan with the rescan checkbox enabled
- Migrating from songs without tags to songs with tags:
    - Scan with "Match title" with the new audio files, then again with "Match title and artists" to update the metadata but preserve stats like play counts, and playlists. 
- You have multiple versions of the same song in different folders, but they are being detected as the same song:
    - Enable Strict file names