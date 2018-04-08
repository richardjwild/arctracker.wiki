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

I wanted to replace this with some kind of strategy, but to give this refactoring the best chance of success first I had to clean up the code around it

[[Previous: Separating Out the Mixing|Separating Out the Mixing]] |