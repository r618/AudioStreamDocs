# Streaming audio over a LAN

Attach the source component to the sending `AudioSource` or `AudioListener` and the matching client to the receiving `AudioSource`. For low-latency playback, set the client's **Spatial Blend** to `0` before connecting.

To test on one machine, enable **Run In Background** and run one demo in the Editor and the other in a standalone player. Each source demo starts automatically. Use `127.0.0.1` for the IP address and select **Connect** in the client demo.

## OSC

Add `AudioStreamOscSource` to the sender and `AudioStreamOscClient` to the receiver.

| Source setting | Value |
| --- | --- |
| **Remote IP** | Use the receiver's IP address or `255.255.255.255` for local broadcast. |
| **Remote Ports** | Include each client's **Connect Port** (default `7000`). |
| **OSC Address** | Set the same address on both ends (default `/as/audio`). |

See `AudioStreamOscSourceDemo` and `AudioStreamOscClientDemo`.

## NetMQ

Set **Server IP** on `AudioStreamNetMQClient` to the address shown by `AudioStreamNetMQSource` and **Server Transfer Port** to the source's **Listen Port** (default `33000`).

Enter a reachable IPv4 address. The client rejects an empty address or `0.0.0.0`.

See `AudioStreamNetMQSourceDemo` and `AudioStreamNetMQClientDemo`.

## Playback controls and codecs

For manual control, disable **Auto Start Source** and **Auto Start Client**. Call `StartSource()` and `StopSource()` on the sender and `StartClient()` and `StopClient()` on the receiver.

Restart the source after changing codecs.

- **Opus** requires a mono or stereo speaker layout on the sender and defaults to 960 samples per channel.
- **PCM** sends 16-bit samples and supports multichannel audio. For OSC, match the client's DSP buffer size and speaker layout to the sender's.
