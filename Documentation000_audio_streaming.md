# Streaming and runtime decoding

| Component | Use |
| --- | --- |
| `AudioStreamMinimal` | Play directly on a selected [output device](Documentation020_system_outputs.md). |
| `AudioStream` | Play through a Unity `AudioSource` for mixing, effects and [3D audio](Documentation030_3D_spatialisation.md). |
| `AudioStreamRuntimeImport` | Decode a file or URL into PCM samples and an `AudioClip`. |
| `AudioStreamMemory` | Decode audio from a memory buffer. |

## Start playback

1. Put each `AudioStream` on its own GameObject with a dedicated `AudioSource`.
2. Set **Url** to a local path, an HTTP or HTTPS URL, or a PLS, M3U or M3U8 playlist. Local paths can be absolute, relative (`./Assets/StreamingAssets/FILE.mp3`) or prefixed with `file://`.
3. Use `AUTODETECT` for **Stream Type** unless you know the format. For network playback on iOS, select the format explicitly.
4. Enable **Play On Start** or wait for `ready` and call `Play()`.

Continuous streaming retries playback after connection errors and restarts files at the end. The read limit is approximately 4 GiB per stream.

`AudioStreamDemo` shows how to handle `OnPlaybackStarted`, `OnPlaybackPaused`, `OnPlaybackStopped` and `OnTagChanged`. For Bluetooth playback on iOS, see [mobile setup](Documentation060_mobiles.md).

## Playlists and network settings

For `.pls`, `.m3u` and `.m3u8` URLs, select the underlying audio format or use `AUTODETECT` where available. The `PLAYLIST` and `USER` stream types are invalid.

AudioStream opens the first entry only, so use a direct URL for any other entry. HLS and nested playlists are unsupported.

- Disable `attemptToResolveUrlRedirection` if the service requires the original URL.
- Set `allowInvalidCertificates` to `false` to validate HTTPS certificates. The default accepts any certificate.

## Formats and startup buffering

AudioStream buffers `blockalign × blockalignDownloadMultiplier` bytes before opening a network stream (default 32 KiB, minimum 2 KiB). Smaller files open when the download finishes.

| Format or source | Settings |
| --- | --- |
| Internet radio | For faster startup, try 2–4 KiB × 1 or 2. Increase the buffer if the stream fails to open. |
| MP3 with embedded artwork | Try 64 KiB × 10 or more if the file fails to open. |
| Ogg Vorbis | For remote files, set `blockalign` to the compressed file size and the multiplier to 1. With no reported length, the download must finish before playback. Live Ogg Vorbis is unsupported. |
| RAW PCM | Set `RAWSoundFormat`, `RAWFrequency` and `RAWChannels` to match the samples. |
| AAC | For local files, try `AUTODETECT` or the platform decoder (`AUDIOQUEUE` on iOS, `MEDIACODEC` on Android). |
| MIDI | Select `MIDI` to specify the format explicitly. |

## Offline playback

For HTTP and HTTPS sources, **Download To Cache** saves the original audio and replaces any previous download for that URL. Use one downloader per URL and get the file path from `OnPlaybackStopped`.

**Play From Cache** uses the saved file if available and otherwise opens the network source. For playlists, use the original playlist URL. If you open the saved audio in another player, check the file extension.

See [Local disk cache](Documentation.md#local-disk-cache) for storage locations.

## AudioStreamRuntimeImport

Use `AudioStreamRuntimeImport` for local files and fast network sources. For live radio, use `AudioStream` or `AudioStreamMinimal`.

`OnSamplesCreated` returns interleaved floating-point PCM samples, channel count and sample rate. `OnAudioClipCreated` returns a new `AudioClip`, which you should release after use.

`file_size` is the encoded size in bytes, or `null` if unknown. `decoded_bytes` counts uncompressed PCM bytes.

Enable `overwriteCachedDownload` to refresh a cached import, or set `cacheIdentifier` to keep several imports from the same URL. See `AudioStreamRuntimeImportDemo`.

## AudioStreamMemory

Set `memoryLocation` to the buffer's `IntPtr` and `memoryLength` to its size in bytes, then call `Play()` once `ready` is true. Keep the buffer valid until decoding stops. For raw PCM, select `RAW` and set the sample format, rate and channel count.

Leave `cacheIdentifier` empty to decode the buffer on each call, or assign a unique identifier per buffer to reuse decoded samples. `AudioStreamMemory` provides the same sample and clip events as `AudioStreamRuntimeImport`. See `AudioStreamMemoryDemo`.
