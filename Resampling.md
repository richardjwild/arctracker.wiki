Having begun extracting functions into `resample.c` I figured I might as well continue on these lines. By accident I seemed to have dived straight into the heart of the play routine, but I was happy to get the hardest stuff out of the way first. But first I decided I could not live with Code::Blocks any more, its refactoring tools were simply too primitive and it had crashed on me twice. So I found [CLion](https://www.jetbrains.com/clion/) by JetBrains and installed that, since I have an all-products licence anyway.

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

I then [renamed](https://github.com/richardjwild/arctracker/commit/1cb5e8d33af64f6a4b6f48708e4a0a78fbe7accb) `channel_currently_playing` to `channel_playing` and made it a `bool` instead of this crazy `yn` type I created -  I have no idea what the hell was I thinking there. Now all of this was dancing around the real refactoring I wanted to do, but I always find the big change much easier if I clean up all the small stuff first. I then renamed `volume` to `gain` and [extracted out](https://github.com/richardjwild/arctracker/commit/0a28061e86f9b294163c2ad5af8f6c27ae661c76) a function to adjust the gain of a sample.

Finally it was time for the major refactoring, and I [moved the resampling code](https://github.com/richardjwild/arctracker/commit/3a66509a866f067a0f21ec92aaa839b994f69344) out into a new function in `resample.c`. In the next commit I also [moved the code to output silence when the sample ends](https://github.com/richardjwild/arctracker/commit/33e3fe191ca4c0d376b559efaf7257fa3e54bd19) which enabled `write_channel_audio_data` to be greatly simplified. I then [extracted some functions](https://github.com/richardjwild/arctracker/commit/50312129092d68b26c9cb4d4c250ae7f01fed929) inside `resample.c` and made `sample_repeats` into a boolean.

Things were now looking a lot tidier, so I took the opportunity to [refactor write_channel_audio_data](https://github.com/richardjwild/arctracker/commit/888c0b1e28fe60e8044328c1e1f18078e1914ba3). Then it was time for the other big change - I could now [remove all references to phase increments](https://github.com/richardjwild/arctracker/commit/59355ca6dd4014ab3563b294a15fab8bd698fe70) and handle all that inside `resample.c`. Finally, I thought better of the second loop that fills the remainder of the resample buffer with silence, and instead simply [memset-ed it all to zero](https://github.com/richardjwild/arctracker/commit/f26451ad1557797e732e441bcf8c0e13f2c60061) before doing the resampling, figuring that this would probably be more efficient than any code I could write anyway.

When I was done, I had changed a function that previously looked like this:

```
void write_channel_audio_data(
	int p_ch,
	channel_info *p_voice_info,
	long p_nframes,
	char p_buffer_shifter,
	long p_bufptr,
	mono_stereo p_stereo_mode,
	unsigned char p_volume,
	int stridelen)
{
	long *bptr = channel_buffer + p_bufptr;
	unsigned char mlaw;
	long i = p_nframes, rval, lval;
	void *sptr;

	while (i--) {
		if (p_voice_info->channel_currently_playing == YES) {
			sptr = p_voice_info->sample_pointer + p_voice_info->phase_accumulator;
			mlaw = *(unsigned char *)sptr;

			/* adjust volume (NOTE: logarithmic) */
			if (mlaw > (255 - p_voice_info->volume)) mlaw -= (255 - p_voice_info->volume);
			else mlaw = 0;

			/* increment phase accumulator */
			p_voice_info->phase_acc_fraction += p_voice_info->phase_increment;
			p_voice_info->phase_accumulator += p_voice_info->phase_acc_fraction >> 16;
			p_voice_info->phase_acc_fraction -= (p_voice_info->phase_acc_fraction >> 16) << 16;

			/* end of sample? */
			if (p_voice_info->sample_length <= p_voice_info->phase_accumulator)
				/* if sample repeats then set accumulator back to repeat offset */
				if (p_voice_info->sample_repeats == YES) p_voice_info->phase_accumulator -= p_voice_info->repeat_length;
				else p_voice_info->channel_currently_playing = NO;

			/* convert mu-law to linear signed */
			rval = lval = *(log_lin_tab + mlaw);

			/* adjust volume and set stereo */
			if (p_stereo_mode == STEREO) {
				lval = (lval * p_voice_info->left_channel_multiplier * p_volume) >> 16;
				rval = (rval * p_voice_info->right_channel_multiplier * p_volume) >> 16;
			} else lval = (lval * p_volume) >> 9;
		} else lval = rval = 0; /* silence is golden :) */

		/* copy values to the channel buffer */
		*(bptr++) = lval;
		*(bptr++) = rval;
		bptr += stridelen;
	}
}
```

into one that looked like this instead:

```
void write_channel_audio_data(
	channel_info* voice,
	long frames_to_write,
	long channel_buffer_index,
	mono_stereo stereo_mode,
	unsigned char master_gain,
	int stride_length)
{
    unsigned char* resample_buffer = resample(voice, frames_to_write);
    for (long frame = 0; frame < frames_to_write; frame++)
    {
        unsigned char mu_law = resample_buffer[frame];
        mu_law = adjust_gain(mu_law, voice->gain);
        long linear_signed = log_lin_tab[mu_law];

        long left, right = 0L;
        if (stereo_mode == STEREO)
        {
            left = (linear_signed * voice->left_channel_multiplier) >> 16;
            right = (linear_signed * voice->right_channel_multiplier) >> 16;
        }
        else
        {
            left = linear_signed >> 9;
        }

        channel_buffer[channel_buffer_index++] = left * master_gain;
        channel_buffer[channel_buffer_index++] = right * master_gain;
        channel_buffer_index += stride_length;
    }
}
```

which still isn't perfect, but it's a great deal better than it was. It was pretty easy to reason about what it was doing now, and meanwhile all the code handling the sample rate conversion was held in `resample.c` which looked like this:

```
#include <stdlib.h>
#include "arctracker.h"
#include "heap.h"

#define PITCH_QUANTA 2047
#define PHASE_INCREMENT_CONVERSION (60000L * 3575872L)

long* phase_increments;
unsigned char* resample_buffer;

void calculate_phase_increments(long sample_rate)
{
    phase_increments = (long*) allocate_array(PITCH_QUANTA, sizeof(long));

    for (int period=1; period<=PITCH_QUANTA; period++)
        phase_increments[period - 1] = PHASE_INCREMENT_CONVERSION/(period * sample_rate);
}

void allocate_resample_buffer()
{
    resample_buffer = (unsigned char*) allocate_array(BUF_SIZE, sizeof(unsigned char));
}

void increment_phase_accumulator(channel_info *voice)
{
    voice->phase_acc_fraction += phase_increments[voice->period];
    voice->phase_accumulator += voice->phase_acc_fraction >> 16;
    voice->phase_acc_fraction -= (voice->phase_acc_fraction >> 16) << 16;
}

bool end_of_sample(const channel_info *voice)
{
    return voice->phase_accumulator > voice->sample_length;
}

void loop_sample(channel_info *voice)
{
    voice->phase_accumulator -= voice->repeat_length;
}

unsigned char* resample(channel_info* voice, long frames_to_write)
{
    unsigned char* sample = voice->sample_pointer;
    long frame;

    memset(resample_buffer, 0, BUF_SIZE);

    for (frame = 0; voice->channel_playing && frame < frames_to_write; frame++)
    {
        resample_buffer[frame] = sample[voice->phase_accumulator];
        increment_phase_accumulator(voice);
        if (end_of_sample(voice))
        {
            if (voice->sample_repeats)
                loop_sample(voice);
            else
                voice->channel_playing = false;
        }
    }

    return resample_buffer;
}
```

All in all I was very satisfied with my day's work.

[[Previous: Let The Refactoring Begin|Let The Refactoring Begin]] | [[Next: Removing Pointless Features|Removing Pointless Features]]