# 3D audio

## Unity spatialization

For `AudioStream` and `AudioStreamInput`, set **Spatial Blend** on the `AudioSource` between `0` (2D) and `1` (fully 3D). See `UnitySpatializerDemo` and `AudioStreamInputDemo`.

For [Google Resonance Audio](https://developers.google.com/resonance-audio/), [Oculus Integration](https://developer.oculus.com/downloads/package/unity-integration/) or [Steam Audio](https://valvesoftware.github.io/steam-audio/), add `AudioStream` to the GameObject with the configured `AudioSource`.

## Resonance through FMOD

Add a Resonance component to the sound's GameObject and adjust its 3D settings in the Inspector. These components bypass the Unity mixer.

| Component | Source | Device selection |
| --- | --- | --- |
| `ResonanceSource` | A file or stream in a [supported format](Documentation000_audio_streaming.md#formats-and-startup-buffering) | Set **Output Driver ID**. |
| `ResonanceSoundfield` | Ambisonic audio, such as the B-format WAV in `ResonanceSoundfieldDemo` | Set **Output Driver ID**. |
| `ResonanceInput` | Live audio from a recording device | Set **Record Device Id**. Playback uses output 0. |

The listener uses the main camera's transform unless you assign another one.

Each `ResonanceSource`, `ResonanceSoundfield` and [`AudioStreamListener`](Documentation031_audiolisteners.md) uses one of [FMOD's eight systems](https://www.fmod.com/docs/2.03/api/core-api-common.html#fmod_max_systems). The available count depends on other active FMOD systems.

For scripting examples, see `ResonanceSourceDemo`, `ResonanceSoundfieldDemo` and `ResonanceInputDemo`.
