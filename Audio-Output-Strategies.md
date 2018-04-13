The result of the good work so far naturally drew my attention to the `write_audio_data` function, which was quite messy, mainly as a result of the ugly `#ifdef` directive that switched in and out the ALSA api call, if it was available:

```
    __int16_t *audio_buffer = mix(channel_buffer, p_module->num_channels);
    /* send the data to the audio device */
    if (p_api == OSS) {
        ssize_t len = write(*(int *)p_ah_ptr, audio_buffer, BUF_SIZE);
        if (len == -1) {
            perror("audio write");
            return (AUDIO_WRITE_ERROR); /* bomb out */
        }
    } else if (p_api == ALSA) {
#ifdef HAVE_LIBASOUND
        snd_pcm_sframes_t err = snd_pcm_writei (*(snd_pcm_t **)p_ah_ptr, audio_buffer, nframes);
        if (err != nframes) {
            fprintf (stderr, "write to audio interface failed (%s)\n", snd_strerror (err));
            return (ALSA_ERROR); /* bomb out */
        }
#else
        1; /* this should not happen */
#endif
    }
```

I especially liked the `/* this should not happen */.` Yeah, right.

So I wanted to replace this with some kind of strategy, where the OSS and ALSA output can be switched without this code even knowing about it. But to give this refactoring the best chance of success, first I had to clean up the code around it. What I felt was the first problem was all this calculation concerning `BUF_SIZE`. Indeed the constant was seemingly being treated in places as the buffer size in bytes, and in other places as the buffer size in frames:

```
$ grep BUF_SIZE *.c
play_mod.c:long channel_buffer[BUF_SIZE * MAX_CHANNELS];
play_mod.c:    allocate_audio_buffer(BUF_SIZE);
play_mod.c:				nframes>((BUF_SIZE - bufptr)>>2)?((BUF_SIZE - bufptr)>>2):nframes,
play_mod.c:			frames_written = nframes>((BUF_SIZE - bufptr)>>2)?((BUF_SIZE - bufptr)>>2):nframes;
play_mod.c:		if (bufptr == BUF_SIZE) {
play_mod.c:				ssize_t len = write(*(int *)p_ah_ptr, audio_buffer, BUF_SIZE);
resample.c:    resample_buffer = (unsigned char *) allocate_array(BUF_SIZE, sizeof(unsigned char));
resample.c:    memset(resample_buffer, 0, BUF_SIZE);
```

This desperately needed to be made more consistent.

[[Previous: Separating Out the Mixing|Separating Out the Mixing]] |