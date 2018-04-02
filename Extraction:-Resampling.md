Having begun extracting functions into `resample.c` I figured I might as well continue on these lines. By accident I seemed to have dived in straight at the hard of the play routine, but I was happy to get the hardest stuff out of the way first. But first I decided I could not live with Code::Blocks any more, its refactoring tools were simply too primitive and it had crashed on me twice. So I found [CLion](https://www.jetbrains.com/clion/) by JetBrains and installed that, since I have an all-products licence anyway.

Immediately it started paying off because CLion tells you about parameters, variables, functions and stuff that aren't being used such as [these parameters](https://github.com/richardjwild/arctracker/commit/a9a751a29590f64f7fc11d2c139d2e7bace33cec) to `write_channel_audio_data`. They got deleted straight away. CLion isn't infallible though, as it reported the `len` variable declared here as being assigned but never used:

```
int nframes = BUF_SIZE >> p_buffer_shifter, i, j, len, err;
```

That turned out not to be true, as I was being cute with it here:

```
if ((len = write(v_audio_fd, audio_buffer, BUF_SIZE)) == -1)
```

But that's really lousy code, so I split it into separate assignment and test. There was a similar one a few lines later:

```
if ((err = snd_pcm_writei (v_pb_handle, audio_buffer, nframes)) != nframes)
```

After that I went on the hunt for unused things. I [deleted a bunch of unused variables](https://github.com/richardjwild/arctracker/commit/24c112ecec7d9f886aa4d4a464ac3e112cd41f8d) and some more [unused parameters](https://github.com/richardjwild/arctracker/commit/08194fc32037cff99c2e3e958e7f037b95916de2) and even a [whole unused function](https://github.com/richardjwild/arctracker/commit/59e707f6697556c202b370ac006ee99e0425a166).

With the low hanging fruit all cleared, I turned my attention to what I wanted to do next. I wanted to take the sample rate conversion out of `write_channel_audio_data` entirely and place it in `resample.c`. To begin with however, I [rewrote a while loop into a for loop](https://github.com/richardjwild/arctracker/commit/36b6f6cb747bdbe72f0b0fce04f19bfdc8ee8cdc) and renamed a function parameter for greater readability. I then [reduced the levels of indentation](https://github.com/richardjwild/arctracker/commit/a2aacebf0434352f63b74b9428f352bc19f62da5) in the function by separating the writing of audio and the writing of silence into two loops. The first loop writes audio data, if there is any, until the buffer is full or the sample runs out. The second loop fills up the rest of the buffer with silence.

I then [renamed](https://github.com/richardjwild/arctracker/commit/1cb5e8d33af64f6a4b6f48708e4a0a78fbe7accb) `channel_currently_playing` to `channel_playing` and made it a boolean instead of this crazy `yn` type I created, because what the hell man. All this is dancing around the real refactoring I wanted to do, but I always find the big change much easier if I clean up all the small stuff first. I then renamed `volume` to `gain` and [extracted out](https://github.com/richardjwild/arctracker/commit/0a28061e86f9b294163c2ad5af8f6c27ae661c76) a function to adjust the gain of a sample.

Finally it was time for the major refactoring, and I [moved the resampling code](https://github.com/richardjwild/arctracker/commit/3a66509a866f067a0f21ec92aaa839b994f69344) out into a new function in `resample.c`. In the next commit I also [moved the code to output silence when the sample ends](https://github.com/richardjwild/arctracker/commit/33e3fe191ca4c0d376b559efaf7257fa3e54bd19) which enabled `write_channel_audio_data` to be greatly simplified. I then [extracted some functions](https://github.com/richardjwild/arctracker/commit/50312129092d68b26c9cb4d4c250ae7f01fed929) inside `resample.c` and made `sample_repeats` into a boolean.

Things were now looking a lot tidier, so I took the opportunity to [refactor write_channel_audio_data](https://github.com/richardjwild/arctracker/commit/888c0b1e28fe60e8044328c1e1f18078e1914ba3). Then it was time for the other big change - I could now [remove all references to phase increments](https://github.com/richardjwild/arctracker/commit/59355ca6dd4014ab3563b294a15fab8bd698fe70) and handle all that inside `resample.c`. Finally, I thought better of the second loop that fills the remainder of the resample buffer with silence, and instead simply [memset-ed it all to zero](https://github.com/richardjwild/arctracker/commit/f26451ad1557797e732e441bcf8c0e13f2c60061) before doing the resampling, figuring that this would probably be more efficient than any code I could write anyway.

[[Previous: Let The Refactoring Begin|Let The Refactoring Begin]] |