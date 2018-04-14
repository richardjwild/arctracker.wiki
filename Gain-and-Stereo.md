In the previous chapter I had threatened to extract the gain/volume adjustment and stereo panning into its own module, so I decided the time had come to [do just that](https://github.com/richardjwild/arctracker/commit/3cce20caf6d32963f19e6c9e880c9d07315adca6). There were quite a lot of changes in that commit, but in a nutshell I created a new compilation unit [gain.c](https://github.com/richardjwild/arctracker/blob/3cce20caf6d32963f19e6c9e880c9d07315adca6/gain.c) with associated [header file](https://github.com/richardjwild/arctracker/blob/3cce20caf6d32963f19e6c9e880c9d07315adca6/gain.h) defining these:

```
#include "play_mod.h"

typedef struct
{
    long l;
    long r;
} stereo_frame_t;

stereo_frame_t apply_gain(unsigned char mu_law_sample, channel_info *voice);
```

I altered [write_audio.c](https://github.com/richardjwild/arctracker/blob/3cce20caf6d32963f19e6c9e880c9d07315adca6/write_audio.c) to use the new `apply_gain` function and also redefined the channel buffer as an array of `stereo_frame_t` rather than long, which by itself cleaned up the code nicely.

[[Previous: Audio Output Strategies|Audio Output Strategies]] | 