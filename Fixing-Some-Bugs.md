So far, apart from early on fixing some warnings, I had stuck to refactoring only. I had changed the code while trying to keep its behaviour the same. When refactoring, you normally rely on your regression suite to ensure that your changes have not inadvertently changed the behaviour of the program, but Arctracker was developed long before I learned about TDD and it did not have any automated tests, so regression test was to compile it and play a module to ensure the behaviour was still correct. I still stuck to making small incremental changes. But there were some obvious bugs in the program that were bothering me sufficiently that I decided now was the time to fix them. They were:

1. The ALSA playback was very unreliable: most of the time it would fail with a "broken pipe" error before it began.
1. The audio playback did not begin at the beginning of the song: the first fraction of a second of sound would be lost.
1. Similarly, the last fraction of second of sound at the end of playback would also be lost.

The first issue, while the most serious, was also the [easiest to fix](https://github.com/richardjwild/arctracker/commit/7331ae9d0f03aaf67b81d328dbe5eca06b3c2b6e). It turned out that I was wrong in thinking that the program should bomb out when `snd_pcm_writei` returned a negative value. This condition indicates a buffer over/underrun and, instead, the recommended action is to call `snd_pcm_recover`:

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

Next I turned my attention to the playback being slightly cut off at the end of the tune. I reasoned that this was probably due to the application either not writing all the remaining audio data to the device, or not flushing the audio buffer, or a combination of both, so I [added a finish function](https://github.com/richardjwild/arctracker/commit/f3a29ed5aaf55520ca613d89f86de9bf6a1f272a) to the audio API which calls `snd_pcm_close` for ALSA, and simply closes the file for OSS playback, and then made sure to call `finish()` when playback ends. I noticed also that the main loop in `play_module` could exit with some frames in the channel buffer unwritten, so I [made sure](https://github.com/richardjwild/arctracker/commit/873cf6432243f8894a0c88cda2a1ff7187f84159) to [mix and send](https://github.com/richardjwild/arctracker/commit/4fcfbeb06eb406e81832de721086540508ee52d2) the data remaining in the channel buffer, which required adding another parameter to `write_audio` as well. Now the song was playing all the way to the finish when played back through OSS, but not through ALSA. The complete fix for the latter was achieved when I added a call to `snd_pcm_drain` just before calling `snc_pcm_close`.

The missing audio at the beginning of playback was more difficult to understand. The audio data was undoubtedly being written, so why would it get chopped off? Since I had fixed the "broken pipe" problem with ALSA playback, it was now exhibiting a strange problem wherein playback was usually delayed by a short and random period of clicky noise, like it was playing back some uninitialised data in the audio buffer for a few cycles. I'd love to say that I got to the bottom of the issue, but I never did. Instead I ameliorated the issue by [writing sixteen buffers' worth of silence](https://github.com/richardjwild/arctracker/commit/2a654b7eaeafdd2d91704f1c62330a484faa6f55) before playback begins, which seemed to avoid any clicks or pops in ALSA and also ensured that playback began at the start of the tune.

---

N.B. at the time of writing I was developing in a VirtualBox VM running Ubuntu on my Macbook. Some time later, I got a new laptop on which I installed Ubuntu natively. At that point the problem vanished at the beginning of playback. It also never occurred on my Macbook running natively, when later still I added support for Portaudio. I concluded it was something weird about the virtual machine, not a bug in Arctracker. I removed the hack that output sixteen buffers of silence at the beginning of playback and forgot all about it.

[[Previous: Gain and Stereo|Gain and Stereo]] | [[Next: Trigger Warning|Trigger Warning]]