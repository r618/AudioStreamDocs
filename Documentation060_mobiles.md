# Audio on iOS and Android

## iOS playback

For HTTP streams, configure **Allow downloads over HTTP** in [iOS Player settings](https://docs.unity3d.com/6000.3/Documentation/Manual/class-PlayerSettingsiOS.html). Bluetooth playback alone requires no AudioStream scripting symbol.

## iOS recording

1. Under **Player > iOS > Other Settings**, enable **Prepare iOS for Recording** and enter a **Microphone Usage Description**.
2. Enable **Force iOS Speakers when Recording** to monitor through the built-in speakers.

## External and Bluetooth devices on iOS

Use `AudioStreamInput_iOS_ExternalDevices` for an external or Bluetooth microphone. To choose the input from a script, disable **Record On Start**, wait for `ready`, then set `recordDeviceId` to the index in `AvailableInputs()` and call `StartCoroutine(input.Record())`.

Run `AudioStreamInput_iOS_ExternalDevicesDemo` on an iOS device. Select **Update audio session** if the input list doesn't refresh after connecting or disconnecting a device.

## Background audio on iOS

In iOS Player settings, turn on **Enable Custom Background Behaviors** and select background audio. In the exported Xcode project, check that **Required background modes** includes audio playback.

If another plug-in subclasses `UnityAppController`, chain it with `AudioStreamAppController`. AudioStream doesn't provide Control Center or lock screen controls.

## Android

See [Android recording](Documentation010_recording_and_inputs.md#android-recording) for microphone permissions and OpenSL ES.

For a quick test in an exported Gradle project, check whether the activity pauses Unity in `onPause()`. Skipping that pause may keep audio playing on some devices. For proper background playback and media controls, you will have to use [Android playback service](https://developer.android.com/media/media3/session/background-playback).