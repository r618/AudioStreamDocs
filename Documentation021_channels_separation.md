# Routing and splitting audio channels

## Route audio to speakers

A [mix matrix](https://www.fmod.com/docs/2.03/api/core-api-channelcontrol.html#channelcontrol_setmixmatrix) sets the gain from each input to each output. Use one row per output and one column per input. For mono audio on the right speaker only, use gains of `0` and `1`.

- **Unity audio** — Wait for `ready`, then call `AudioSourceOutputDevice.SetUnitySound_MixMatrix(matrix, outchannels, inchannels)` with a flat `float[]` in row order. The last matrix applies to all `AudioSourceOutputDevice` components on that output. See `AudioSourceOutputChannelsDemo`.
- **Files and URLs** — For independent speaker assignments, pass a `float[,]` matrix to `MediaSourceOutputDevice.StartUserSound` for each sound. To change it during playback, call `SetMixMatrix` with the current channel. Update the channel from the `out` parameter after each successful `PlayUserSound` call. See `MediaSourceOutputDeviceDemo` and `MediaSourcePlaybackDemo`.

## Split audio into mono sources

Assign **Audio Source Channel Prefab** as shown in the demo and use `audioSourceChannels` to access each mono source.

| Component | Channels | Demo |
| --- | --- | --- |
| `AudioStreamInputChannelsSeparation` | Recording device inputs | `AudioStreamInputChannelsSeparationDemo` |
| `AudioSourceChannelsSeparation` | Channels in the playing source's audio buffer | `AudioSourceChannelsSeparationDemo` |
| `AudioClipChannelsSeparation` | Channels after Unity import settings are applied | `AudioClipChannelsSeparationDemo` |

For `AudioClipChannelsSeparation`, set the clip's **Load Type** to **Decompress On Load**.
