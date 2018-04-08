Next I turned my attention to the `output_data` function. This was doing two things: mixing down the channels into a single stereo audio data buffer, and then calling the appropriate API to output the sound. I wanted to put the mixing into a separate file so I moved the audio API calls up into `write_audio_data` and [created mix.c](https://github.com/richardjwild/arctracker/commit/f7c758bbdf6053a88e4f57ac2b22ab868d0cff8f) where I put the code for mixing the audio channels down. I also made `mix.c` responsible for allocating the audio output buffer. This change took quite a while to debug, the details of which I won't bore you with here.

The next thing was this awkward byte manipulation code:

```
audio_buffer[audio_buffer_index++] = (unsigned char) (lval & 0xff);	
audio_buffer[audio_buffer_index++] = (unsigned char) ((lval >> 8) & 0xff);	
audio_buffer[audio_buffer_index++] = (unsigned char) (rval & 0xff);	
audio_buffer[audio_buffer_index++] = (unsigned char) ((rval >> 8) & 0xff);
```
I really don't understand why I thought that I had to do everything myself back then. So I declared the audio buffer in terms of `__int16_t` instead of `unsigned char` and managed to [replace six lines of code with two](https://github.com/richardjwild/arctracker/commit/037fb3ee908f8d379ba8b26db7aca5ae106eb7aa).

The most important factor in clean code is good naming, so I took the opportunity to [improve some of the names](https://github.com/richardjwild/arctracker/commit/a45438bbfa41f8c4c6c96d6e50009f227d765315).

Now that `mix.c` was responsible for allocating the audio buffer, it could remember the buffer size, which enabled me to [remove a parameter](https://github.com/richardjwild/arctracker/commit/1b18da5bf4127b5967b626b5cf92391535e7f381) from the `mix` function.

Finally, I [thought better about the names of my constants](https://github.com/richardjwild/arctracker/commit/69fa3a46408712c2776d18fdc50e321ef8dad757) and then I [inlined the clip function](https://github.com/richardjwild/arctracker/commit/14efdbabf1c8710b0b5310432089bfdd5baa053f) and added the `-Winline` flag so that gcc would warn me if any of the inline-declared functions could not be inlined (all of them could be).

[[Previous: How I Learned to Love Floating point Arithmetic|How I Learned to Love Floating point Arithmetic]] | [[Next: Audio Output Strategies|Audio Output Strategies]]