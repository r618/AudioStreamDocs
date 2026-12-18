# ASIO on Windows

## C# components

Enable **Asio** in `AudioStream/Scripts/Resources/DevicesConfiguration` and use `AudioStreamMinimal` for ASIO playback. `AudioStream` still plays through Unity's `AudioSource`.

Configure the [output device](Documentation.md#device-configuration) and set the ASIO buffers separately.

- Set **ASIO Buffer Size** to the driver's buffer size in samples.
- **ASIO Buffer Count** defaults to 4. Lower values reduce latency but may cause dropouts.

## Native Audio Mixer effects

Add **AudioStream ASIO InputDevice** or **AudioStream ASIO OutputDevice** to a mixer group. The controls match the standard [input](Documentation010_recording_and_inputs.md#audiostream-inputdevice-mixer-effect) and [output](Documentation020_system_outputs.md#audiostream-outputdevice-mixer-effect) effects.

All nonnegative **OutputDevice ID** values route to ASIO output 0. **InputDevice ID** selects the recording device. Set either ID to `-1` to disable that effect.

Both effects use four fixed buffers of 512 samples.

## FlexASIO example

For the C# components, configure [FlexASIO](https://github.com/dechamps/FlexASIO/releases) in [FlexASIO GUI](https://github.com/flipswitchingmonkey/FlexASIO_GUI/releases) and save the settings as the default `FlexASIO.toml`.

| Setting | Value |
| --- | --- |
| Backend | Windows DirectSound |
| Set Buffer Size | On |
| Buffer Size | 256 samples, also set in **ASIO Buffer Size** |
| Input Device and Output Device | Select one of each |
| Set Input Latency and Set Output Latency | Both on |
| Input Latency and Output Latency | 0.1 each |
| Channels | Match the input and output channel counts to the selected devices |
