# FAQ

### Q: Playback errors 403/2004, download failures, "Sign in to confirm you're not a bot", can't play age restricted and/or account content

These errors likely occur due to changes in YouTube's API. All the relevant information will be tracked here: https://github.com/OuterTune/OuterTune/issues/735

### Q: Why can't I modify my synced playlist when I am logged in?

OuterTune has different modes __synced__ playlists. You can change this in `Settings -> Account and sync -> Sync mode`. Setting it to "Read write" allows synced playlist modifications. Likewise, setting it to "Read only" disables all modifications to synced playlists. If you still cannot edit the playlist, it is likely that the playlist is uneditable.

For more information about playlists, see the [playlists section](https://github.com/OuterTune/OuterTune/wiki/Music-Library#playlist-types).

### Q: How to scrobble music to LastFM, LibreFM, ListenBrainz or GNU FM?

Use other music scrobbler music. You can
try [Pano Scrobbler](https://play.google.com/store/apps/details?id=com.arn.scrobble).

### Q: Why is OuterTune not showing in Android Auto?

1. Go to Android Auto's settings and tap multiple times on the version at the bottom to enable
   developer settings
2. In the three dots menu at the top-right of the screen, click "Developer settings"
3. Enable "Unknown sources"
