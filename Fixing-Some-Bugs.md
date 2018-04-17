So far, apart from early on fixing some warnings, I had stuck to refactoring only. I had changed the code while trying to keep its behaviour the same. When refactoring, you normally rely on your regression suite to ensure that your changes have not inadvertently changed the behaviour of the program, but Arctracker was developed long before I learned about TDD and it did not have any automated tests, so regression test was to compile it and play a module to ensure the behaviour was still correct. I still stuck to making small incremental changes. But there were some obvious bugs in the program that were bothering me sufficiently that I decided now was the time to fix them. They were:

1. The ALSA playback was very unreliable: most of the time it would fail to begin with a "broken pipe" error.
1. The audio playback did not begin at the beginning of the stream: the first fraction of a second of sound would be lost.
1. Similarly, the last fraction of second of sound at the end of playback would also be lost.

The first issue, while the most serious, was also the [easiest to fix](https://github.com/richardjwild/arctracker/commit/7331ae9d0f03aaf67b81d328dbe5eca06b3c2b6e). It turned out that I was wrong in thinking when `snd_pcm_writei` returned a negative value that the program needs to fail: this condition indicates a buffer underrun or overrun and, instead, the recommended action is to call `snd_pcm_recover`:

```
snd_pcm_sframes_t frames_written = snd_pcm_writei(
        pcm_handle,
        audio_buffer,
        (snd_pcm_uframes_t) alsa_audio_api.buffer_size_frames);
if (frames_written < 0)
    snd_pcm_recover(pcm_handle, (int) frames_written, SILENT);
```

The example code I found in the ALSA documentation also checked the return value from `snd_pcm_recover` but only printed out an error message when it went negative, rather than exiting, so I decided not to bother, and I set the 3rd argument to 1 to prevent `snd_pcm_recover` from printing error messages too. Having done this, the ALSA sound option now worked reliably every time.

The next thing I did was not a bug fix though, but rather I learned a [neater way of initialising structs](https://github.com/richardjwild/arctracker/commit/6a4411412df052a276b1142e92273f7c98b6c039). Instead of this:

```
audio_api_t oss_audio_api;
oss_audio_api.write = &write_audio;
oss_audio_api.buffer_size_frames = audio_buffer_frames;
oss_audio_api.sample_rate = sample_rate;
```

you can do this:

```
audio_api_t oss_audio_api = {
        .write = write_audio,
        .buffer_size_frames = audio_buffer_frames,
        .sample_rate = sample_rate
};
```

[[Previous: Gain and Stereo]] | 