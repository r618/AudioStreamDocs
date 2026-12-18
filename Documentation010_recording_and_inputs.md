# Recording and monitoring inputs

| Component | Use | Demo |
| --- | --- | --- |
| `AudioStreamInput` | Unity mixing and 3D audio | `AudioStreamInputDemo` |
| `AudioStreamInput2D` | Low-latency 2D monitoring | `AudioStreamInput2DDemo` |
| `ResonanceInput` | Low-latency [3D monitoring](Documentation030_3D_spatialisation.md) on output 0 | `ResonanceInputDemo` |
| `AudioStream InputDevice` | Record into an Audio Mixer group | `InputDeviceUnityMixerDemo` |

## Select an input

1. Add the recording component and disable **Record On Start** for manual control. For `AudioStreamInput2D`, use a GameObject with an `AudioSource` or `AudioListener`.
2. Call `FMOD_SystemW.AvailableInputs` and set `recordDeviceId` to the selected device's `id`.
3. Wait for `ready` to be true before calling `Record()`.

To refresh the list when devices change, add `AudioStreamDevicesChangedNotify` to the scene and call `AvailableInputs` in `OnDevicesChanged`.

Check the selected device's `channels` for its input count. For iOS permissions and Bluetooth devices, see [mobile setup](Documentation060_mobiles.md).

## Latency and resampling

- Adjust the [DSP buffer for output 0](Documentation.md#device-configuration) to change recording latency.
- On `AudioStreamInput` and `AudioStreamInput2D`, disable `resampleInput` to skip sample rate conversion.
- For custom routing on `AudioStreamInput2D`, attach an `AudioSource`, enable `resampleInput` and disable `useUnityToResampleAndMapChannels`. Call `SetCustomMixMatrix` before `Record()` with one row per output and one column per input.

## Capture desktop audio

- **Windows** — Include loopback devices in `AvailableInputs` and select a device marked `[loopback]`. See the [Windows setup example](https://forum.unity.com/threads/audiostream-an-audio-streaming-solution-for-all-and-everywhere.412029/page-3#post-3120495).
- **macOS** — Route the output through a virtual audio driver such as [BlackHole](https://github.com/ExistentialAudio/BlackHole) or [Soundflower](https://github.com/mattingalls/Soundflower), then select that driver as the recording input.

To prevent feedback, mute local monitoring or monitor through a different output.

## Android recording

AudioStream uses OpenSL ES on Android. Grant microphone permission before recording. For playback-only builds, check the merged manifest for `RECORD_AUDIO`.

## AudioStream InputDevice mixer effect

Add **AudioStream InputDevice** to a mixer group and set **InputDevice ID** to the recording device's `id`. To find the default input, check `isDefault` in the list returned by `FMOD_SystemW.AvailableInputs`.

The mixer must process the group for recording to start. Disable **Auto Mixer Suspend** to keep the mixer active during silence and set **InputDevice ID** to `-1` to stop recording.

For Windows ASIO, see [ASIO configuration](Documentation070_ASIO.md).
