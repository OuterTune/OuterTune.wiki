<!-- wiki title: Audio offload -->
# Audio offload

## What is audio offload

Audio offload ("offload" for short) is a setting you can enable that allows the system to use the "offload audio path" for playback, where the DSP handles aspects of playback instead of fully relying on the main CPU. This can reduce power consumption, but this can lead to odd playback issues in some instances.

Offload is disabled by default, but can be toggled in `settings -> Experimental settings` after enabling dev settings, or in  `settings -> Player and audio` in *older* versions of the app.


## Known issues with compatibility
Please note that support for codecs (or offload as a whole) will differ based on Android version, OEM, or SOC vendor. If you enable offload on a device does not support the offload feature (or the codec you are playing is not supported by the device or ExoPlayer) the song will play as if offload is disabled. If you enable offload on a device that supports offload (but imperfectly), it can lead to playback issues.


The following is a non-exhaustive list of issues that may arise after enabling offload. These may not apply to every device, but are common issues.

General issues
- Playback does not stop after you force close the app
- Playback may randomly stop in the middle of the track.
- Resuming from the middle of the track may randomly play the audio from the beginning instead of the point of resumption.


MediaTek
- Playback stops working after around 5-15 seconds

Google Pixel models support gapless offload (Ex. Pixel 9 Series)
- Infinite buffering or no audio when changing tracks of the same sample rate.
- Disabling the gapless offload toggle may help remedy the issue.

When Dirac audio processing is active
- Dirac's processing is often applied as an audio effect. Audio offload cannot be used when an audio effect is active.
