# Multiple listeners for Unity audio

Each `AudioStreamListener` can play the same sources from a different position on a separate [output device](Documentation020_system_outputs.md).

1. Add `AudioStreamListenerAudioSource` to each GameObject with an `AudioSource` you want to hear.
2. Add `AudioStreamListener` to the GameObject that represents the listening position.
3. Drag the source components into the listener's **Audio Stream Listener Audio Sources** list and set **Output Driver ID**.

Repeat steps 2 and 3 for additional listeners, subject to the [FMOD system limit](Documentation030_3D_spatialisation.md#resonance-through-fmod). Listeners start automatically. Use `StopListening()` and `StartListening()` to stop and restart each one independently.

`AudioStreamListenerDemo` shows two listeners with selectable outputs.
