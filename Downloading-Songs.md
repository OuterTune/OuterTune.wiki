# Downloading songs

## Internal downloads, external downloads, and importing external downloads from multiple folders
Download folders can be configured in `Storage` settings. There are three types of downloads

1. `Internal Downloads` are saved in the app’s private storage and aren’t accessible without root.
2. `External Downloads` are saved to your device’s external storage (e.g., /sdcard or micro SD cards) and can be accessed or edited directly with a file explorer. For the External Downloads folder, we recommend choosing an empty folder specifically for song downloads, as OuterTune may modify or delete files in that folder.
3. `Extra Import` folders are read-only and used for loading additional songs. OuterTune will never change or delete files in these folders. You can select these folders in the advanced section.

<img src="https://github.com/OuterTune/OuterTune/blob/dev/assets/wiki/download_settings.png" alt="Download settings" height="400">

### Modifying Internal Downloads
Internal downloads cannot be modified directly by the user or through third-party apps. You only have the option to download songs, remove downloads, and clear all downloads.

### Modifying External Downloads
When you clear downloads, only `Internal Downloads` are deleted. `External Downloads` and `Extra Import` songs must be removed manually, either through the song’s menu or manually via a file explorer. This is purposefully designed to prevent accidentally wiping all downloads.

### Rescan download folders
Song downloads in the `External Downloads` and `Extra Import` folders are NOT updated automatically. If you manually add, remove, or change files in these folders using a file explorer, you may need to rescan them to update the app’s database. This option is available in `Settings -> Storage -> Advanced`.

### Exporting Internal Downloads to the External Downloads folder
First, ensure you have a designated `External Downloads` folder. Then, under `Settings -> Storage -> Advanced`, tap on "Migrate downloads to external storage…" to migrate internal download to the external storage. This process can take a while and should not be interrupted by the user.

<br>

## Importing downloads from yt-dlp (or other sources)
Additionally, you can also import downloads from other services such as yt-dlp as long as the song id is encased in square brackets in the file name.
- For example... the file is `my song name blah blah [uwbf82ha].opus`. This would register the file as a "download" for the song with id `uwbf82ha`

### Process of importing songs
To import songs, first ensure you have a designated `External Downloads` folder, copy the files to the download directory (you can check in storage settings). Then in the app, go to `Settings -> Storage -> Advanced` and click on "Rescan download folders..." under the advanced section to rescan downloads.


If importing to the `Extra Import` folder (not the main `External Downloads` folder), make to sure to select the folder as an `Extra Import` folder using `Settings -> Folder picker -> "Configure extra download locations..."`. Then rescan the download folders as usual.


This system is for linking local files to pre-existing downloads. You are __probably__ looking for the local media scanner if you want to import an entire folder of songs.

### Possible reasons for songs not importing or registering as a song download
  - The song you are trying to import is unplayable by the app
  - File name is in the wrong format
      - This downloader implementation is a work in progress and thus, only detects file extensions that Android detects as music files. For example, `.webm` files will not work as they are audio files. Changing the extension from `.webm` to `.mka` should work.
  - File name is correct, but Android cannot detect it. You should verify with other music players if the file is detectable.
      - Solution: Move the songs to a different folder then back with the **system file explorer** 
  - The song to be imported must already exist in the app database, or else nothing will be registered
      - Solution: Search for the song and add the song to the queue, then rescan. If you are importing a lot of downloads, it would be easier to add all the songs to a playlist, add the entire playlist to the queue, and then try rescanning.


## Advanced

### Hiding downloaded songs from other apps and a note on folders with .nomedia
`External downloads` can be accessed by other music apps (typically through MediaStore). You can insert a blank file named `.nomedia` to blacklist your `External downloads` folder from MediaStore (on a system level), and this will hide the folder from other apps that do not explicitly scan inside .nomedia folders.

