The `Audio` component manages audio resources, and handles playback, mixing, and resampling of audio. The official client implements it through [PortAudio](http://www.portaudio.com/).

Audio
------

Handles PortAudio streams and audio resources.

------

```
void init(uint32_t rate = 32000)
```
Initialize PortAudio and create a stream with sample rate `rate`. Lists version and audio device information. Panics if PortAudio fails to initialize. 32000 is the default because it's the SNES APU's native sample rate.

```
void shutdown()
```
Shutdown PortAudio. This is important, as failing to properly shutdown PortAudio can cause audio devices to remain in a bugged state until reboot. This is automatically called at exit inside `cl_cleanup()`.

```
void play()
```
Start or resume all audio playback.

```
void pause()
```
Pause (mute) all audio playback.

```
uint16_t get_buffer_size()
void set_buffer_size(uint16_t size)
```
Get or set the buffer size (or more accurately, the "frames per buffer") used by PortAudio. Notifies `Audio::SPC` by calling its equivalent function.

```
uint32_t get_sample_rate()
void set_sample_rate(uint32_t rate)
```
Get or set the sample rate used by PortAudio. Notifies `Audio::SPC` by calling its equivalent function.

**Internal functions:**

```
static void stream_finished(void *)
static void init_portaudio()
static bool create_stream(PaStream *stream, PaStreamCallback *callback)
static bool play_stream(PaStream *stream)
```

Audio::SPC
------

SPC loading, playback, and APU manipulation. Implemented through either Blargg's `snes_spc` or Alpha-II's `SNESAPU`, depending on whether `SPC_BLARGG` or `SPC_SNESAPU` is defined. Define `SPC_NONE` to disable SPC support entirely.

------

```
enum Interp
```
Options are `None`, `Linear`, `Gaussian`, `Cubic`, `Sinc`. When using `SPC_BLARGG`, only `Gaussian` is available.

```
void init(uint32_t rate, uint16_t size)
```
Initialize the APU to an empty state. An SPC file must be loaded before playback or manipulation, or it will raise an error.

```
void shutdown()
```
Free memory used by the SPC library.

```
void run()
```
Fill the audio buffer by running the APU. Only used inside `pa_callback`. Disables playback if an error occurs.

```
bool load(const std::string &filename)
```
Load an SPC file and set up the APU state. Must be done any time music is restarted; there is no way to reset a playing SPC to its original state. Returns success.

```
void play()
```
Start or resume SPC playback.

```
void pause()
```
Pause SPC playback. Stops the APU from running. Any attempt to play sound or music in this state will be ignored.

```
void play_sound(uint8_t sfx, int8_t pos = 0)
```
Play a sound using the SNES sound engine. `sfx` is the sound effect ID. `pos` is the stereo position: `0` is the center, `-127` is only the left ear, and `127` is only the right ear.

```
void enable_filter(bool enabled)
```
Enable/disable low and high pass filters to increase accuracy of APU emulation. Only works with `BLARGG_SPC`.

```
void enable_stereo(bool enabled)
```
Enable/disable stereo audio output. Stops SPC (music) playback, requiring the SPC to reloaded. Currently not working.

```
void set_interpolation(Interp type)
```
Set the sample interpolation type.

```
void set_buffer_size(uint16_t size)
```
Set buffer size. Should only be used by `Audio`.

```
void set_sample_rate(uint32_t rate)
```
Set sample rate. Resampling is not implemented yet. Should only be used by `Audio`.

```
void pa_callback()
```
Callback run to fill the PortAudio stream.
