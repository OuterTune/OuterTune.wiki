# Downloading songs

## Internal downloads, external downloads, and importing external downloads from multiple folders
Download folders can be configured in `Storage` settings. There are three types of downloads

1. `Internal Downloads` are saved in the app’s private storage and aren’t accessible without root.
2. `External Downloads` are saved to your device’s external storage (e.g., /sdcard or micro SD cards) and can be accessed or edited directly with a file explorer. For the External Downloads folder, we recommend choosing an empty folder specifically for song downloads, as OuterTune may modify or delete files in that folder.
3. `Extra Import` folders are read-only and used for loading additional songs. OuterTune will never change or delete files in these folders. You can select these folders in the advanced section.

### Modifying Internal Downloads
Internal downloads cannot me modified directly by the user (outside of the app). You only have the option to download songs, remove downloads, and clear all downloads.

### Modifying External Downloads
When you clear downloads, only `Internal Downloads` are deleted. `External Downloads` and `Extra Import` songs must be removed manually, either through the song’s menu or manually via a file explorer. This is by design to reduce accidental download wipes.

### Rescan download folders
Song downloads in the `External Downloads` and `Extra Import` folders are NOT updated automatically. If you manually add, remove, or change files using a file explorer, you may need to rescan the download folders to update the app’s database. This option is available in the advanced section.

### Exporting Internal Downloads to the External Downloads folder
First ensure you have set an `External Downloads` folder. Then, under advanced, tap on "Migrate downloads to external storage…" to migrate internal download to the external storage. This process can take a while, and please avoid interrupting it. 


## Importing downloads from yt-dlp (or other sources)

Additionally, you can also import downloads from other services such as yt-dlp as long as in the file name the song id is wrapped in square brackets.
- For example... the file is `my song name blah blah [uwbf82ha].opus`. This would be registered as a download for the song with id of `uwbf82ha`

### Process of importing songs
To import songs, first ensure you have set an `External Downloads` folder, copy the files to the download directory (you can check in storage settings). Then in the app, go to `Settings -> Storage -> Advanced` and click on "Rescan download folders..." under the advanced section to rescan downloads.


If you are importing to an `Extra Import` folder (not the main `External Downloads` folder), make to sure to select the folder as an `Extra Import` folder using the folder picker -> "Configure extra download locations...". Then rescan your download folders as you usually would.

### Possible reasons for songs not appearing
  - Song is unplayable by the app
  - File name is the wrong format
      - This downloader implementation is not completed, and thus can only detect files Android detects as music files. For example, `.webm` files will not work as they are audio files. Changing the extension from `.webm` to `.mka` should work.
  - File name is correct, but Android does not detect it. You should verify other music players can detect it.
      - Solution: Move the songs to a different folder then back with the **system file explorer** 
  - Song the download is for does not exist in the app database
      - Solution: Search for the song and add the song to the queue, then rescan. If you are importing a lot of downloads, it would be easier to add all the songs to a playlist, add the entire playlist to the queue, then try rescanning.
