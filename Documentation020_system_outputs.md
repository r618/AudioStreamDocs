# Selecting an output device

| Source | Routing method |
| --- | --- |
| `AudioStreamMinimal` | Set **Output Driver ID** directly. |
| `AudioStream`, any Unity `AudioSource` or a Timeline audio track | Attach `AudioSourceOutputDevice` to the GameObject with the source. |
| Final Unity mix | Attach `AudioSourceOutputDevice` to the main `AudioListener`. |
| Local file or network URL through FMOD | Use `MediaSourceOutputDevice`. |
| Unity Audio Mixer group | Add the **AudioStream OutputDevice** mixer effect on Windows or macOS. |

Call `FMOD_SystemW.AvailableOutputs` to list devices and IDs. Output `0` is the system default. For per-device settings, see [DevicesConfiguration](Documentation.md#device-configuration).

## Route a Unity AudioSource

For multiple outputs, add one `AudioSourceOutputDevice` per device and enable **Mute After Routing** only on the last component. Leave it off on all components to keep Unity's default output audible.

See `AudioSourceOutputDeviceDemo` for device selection and `AudioSourceOutputDevicePrefabDemo` for multiple sources.

## Latency and dropouts

- Start with the default **Input Latency** of 25 ms and increase it if audio drops out.
- If **Best latency** causes dropouts, try a larger DSP buffer. For Windows ASIO, see [ASIO configuration](Documentation070_ASIO.md).

## Play files directly through FMOD

Use `MediaSourceOutputDevice` to [route individual files or streams to different speakers](Documentation021_channels_separation.md). See `MediaSourceOutputDeviceDemo`.

## Handle device changes

Add `AudioStreamDevicesChangedNotify` to the scene and call `AvailableOutputs` in `OnDevicesChanged`. On `AudioSourceOutputDevice` and `MediaSourceOutputDevice`, `OutputDriverID` gives the requested output and `RuntimeOutputDriverID` gives the active one. If the requested device is unavailable, these components fall back to output 0.

## AudioStream OutputDevice mixer effect

Add **AudioStream OutputDevice** to a mixer group and set **OutputDevice ID** to a valid output ID or `-1` to disable routing.

Enable **Output Passthru** to keep the signal in the mixer as well. The two outputs may be slightly out of sync. For custom channel mapping, use a [routing component](Documentation021_channels_separation.md).

`OutputDeviceUnityMixerHotpluggingDemo` refreshes the device list but keeps the selected numeric ID. To follow the same physical device, find its `guid` in the updated list and set the exposed **OutputDevice ID** with `AudioMixer.SetFloat`.
