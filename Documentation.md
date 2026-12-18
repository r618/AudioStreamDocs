# AudioStream for Unity

## Component guides

| Task | Components |
| --- | --- |
| [Stream audio or create clips at runtime](Documentation000_audio_streaming.md) | `AudioStream`, `AudioStreamMinimal`, `AudioStreamRuntimeImport`, `AudioStreamMemory` |
| [Record or monitor an input](Documentation010_recording_and_inputs.md) | `AudioStreamInput`, `AudioStreamInput2D`, `ResonanceInput`, `AudioStream InputDevice` |
| [Select an output device](Documentation020_system_outputs.md) | `AudioSourceOutputDevice`, `MediaSourceOutputDevice`, `AudioStreamMinimal`, `AudioStream OutputDevice` |
| [Route individual channels](Documentation021_channels_separation.md) | Mix matrices and channel separation for inputs, sources and clips |
| [Position sound in 3D](Documentation030_3D_spatialisation.md) | Unity Spatial Blend, `ResonanceSource`, `ResonanceSoundfield`, `ResonanceInput` |
| [Use multiple listeners](Documentation031_audiolisteners.md) | `AudioStreamListener`, `AudioStreamListenerAudioSource` |
| [Broadcast to Icecast](Documentation040_Icecast.md) | `IcecastSource` |
| [Stream between devices on a LAN](Documentation050_LAN_source_client.md) | NetMQ and OSC sources and clients |
| [Configure iOS and Android](Documentation060_mobiles.md) | External devices, recording and background audio |
| [Configure ASIO on Windows](Documentation070_ASIO.md) | Driver selection, buffers and mixer plug-ins |

## Run the demos

Put `Assets/AudioStream/Demo/_MainScene/AudioStreamMainScene` first in the build's scene list, then add all scenes from `Assets/AudioStream/Demo/_Scenes/`. Keep the demo files in `Assets/StreamingAssets/AudioStream/`.

- For API examples, see the scripts under `AudioStream/Demo/`.
- On desktop, enable **Run In Background** to keep audio playing when the app loses focus. See [mobile settings](Documentation060_mobiles.md) for iOS and Android.
- For HTTP demos, switch to HTTPS URLs or set **Allow downloads over HTTP** under **Player > Other Settings > Configuration** to allow downloads in your build.

## Playback and recording

For manual streaming or recording, wait for `ready` before calling `Play()` or `Record()`. If you disable and re-enable a running component, restart playback or recording manually.

For playback without a Unity `AudioSource`, use `AudioStreamMinimal`, `MediaSourceOutputDevice`, `ResonanceSource` or `ResonanceSoundfield`.

## Device configuration

In `AudioStream/Scripts/Resources/DevicesConfiguration`, select the entry matching the output ID. The supplied entry for output 0 leaves FMOD's defaults unchanged.

For [RAW speaker mode](https://www.fmod.com/docs/2.03/api/core-api-common.html#fmod_speakermode), set **Num Of Raw Speakers** and configure the [mix matrix](Documentation021_channels_separation.md#route-audio-to-speakers). FMOD's [channel width limit](https://www.fmod.com/docs/2.03/api/core-api-common.html#fmod_max_channel_width) is 32.

For [ASIO](Documentation070_ASIO.md) on C# components, set **ASIO Buffer Size** to match the driver.

## Local disk cache

Enter absolute or relative paths in `AudioStream/Support/Resources/AudioStreamRuntimeSettings`, or leave either field blank to use its default.

| Setting | Contents | Default |
| --- | --- | --- |
| **Download Cache Path** | Original compressed streams for offline playback | `AudioStream_DownloadCache` under `Application.persistentDataPath` |
| **Temporary Directory Path** | Decoded samples for `AudioStreamRuntimeImport` and `AudioStreamMemory` | `Application.temporaryCachePath` |

## Save audio to a WAV file

`GOAudioSaveToFile` writes 16-bit PCM WAV files. Enable `autoStart` to capture the GameObject's audio automatically, or call `StartSaving()` and `StopSaving()` yourself.

To save samples from another source, disable `autoStart` and `useThisGameObjectAudio`, call `StartSaving(fileName, channels, sampleRate)` and pass each buffer to `AddToSave`.

Files go to `StreamingAssets` on desktop and [`Application.persistentDataPath`](https://docs.unity3d.com/ScriptReference/Application-persistentDataPath.html) on iOS, Android and WSA. On iOS, enable **Application supports iTunes file sharing** to retrieve recordings from a computer.

## IL2CPP runtime checks

For [IL2CPP builds](https://docs.unity3d.com/6000.3/Documentation/Manual/scripting-backends-il2cpp.html), selected audio methods disable null, array bounds and division-by-zero checks. If your project lacks the `Il2CppSetOptionAttribute` assembly, add it before building.

1. Create a folder under `Assets/` and add an assembly definition named `Il2CppSetOptionAttribute`.
2. Find `Il2CppSetOptionAttribute.cs` in your Unity installation under `Data/il2cpp` on Windows or `Contents/il2cpp` on macOS, then copy it into the new folder.
3. Set **Scripting Backend** to **IL2CPP** for the target platform. Unity should set [`ENABLE_IL2CPP`](https://docs.unity3d.com/6000.3/Documentation/Manual/scripting-symbol-reference.html) automatically.

## Source code license

You may use AudioStream and its source code in any of your projects. Do not publish the source for public access. If you substantially modify the source infrastructure, please include this attribution.

> Uses AudioStream Unity package (c) 2016-2026 Martin Cvengros, https://r618.github.io/