# Broadcasting to Icecast

## Connect a source

1. Add `IcecastSource` to the GameObject with the `AudioSource` for one source or the `AudioListener` for the full mix.
2. Set **Hostname**, **Port** and **Mount Point** to match your Icecast server. Enter the password for the `source` account in **Password**.
3. Choose a codec and set **Channels** to match the signal reaching `IcecastSource`. Enable **Listen** for local monitoring.
4. Enable **Auto Connect On Start** or call `Connect()`, then play the source. Call `Disconnect()` to end the broadcast.

In `IcecastSourceDemo`, select **Play** or **Record**, then **Connect**. With the demo's default host, port and mount point, open `http://localhost:8000/stream` in a compatible player on the same machine.

## Choose a codec

| Codec | Requirements |
| --- | --- |
| `OGGOPUS` | Mono or stereo at 8, 12, 16, 24 or 48 kHz. Set `KBitrate` in kbit/s. |
| `OGGVORBIS` | Stereo at 40 kHz or higher, variable bitrate. |
| `PCM16` | Match the client's sample rate and channel count to Unity's output. Allow 192 kB/s for 48 kHz stereo. |

For an AudioStream client, choose `PCM16` on the sender. On the client, set **Stream Type** to `RAW`, `RAWSoundFormat` to `PCM16`, `RAWFrequency` to the sender's `AudioSettings.outputSampleRate` and `RAWChannels` to the broadcast channel count.

AudioStream [rejects live Ogg Vorbis streams](Documentation000_audio_streaming.md#formats-and-startup-buffering).
