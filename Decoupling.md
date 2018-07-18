I finished the last chapter cleaning up `play_mod.c` but I still wasn't done. I [did a bit more cleaning](https://github.com/richardjwild/arctracker/commit/94b6dd5bf5a6e5c685c2b3c1cda4c1e9e6fb6d34) by moving a couple of function definitions down for consistency, and I altered the `initialise_voices` function to make it create, and return the voices array, rather than receiving a pointer to an existing array to be populated. I also made the `num_channels` field in the `module_t` struct an `int` instead of a `long`, because there was no need to hold this in a long. Probably the reason for using a long stemmed ultimately from the data format of the module files, and this got me thinking. I really didn't want details from the file formats leaking out, I had encapsulated that stuff in `tracker_module.c` and `desktop_tracker_module.c` and that is where I wanted them to stay. But look at this:

```
typedef struct
{
    char *format;
    char name[MAX_LEN_TUNENAME];
    char author[MAX_LEN_AUTHOR];
    int num_channels;
    unsigned char default_channel_stereo[MAX_CHANNELS];
    int initial_speed;
    int tune_length;
    int num_patterns;
    int num_samples;
    sample_t *samples;
    __uint8_t sequence[MAX_TUNELENGTH];
    void *patterns[NUM_PATTERNS];
    __uint8_t pattern_lengths[NUM_PATTERNS];
    size_t (*decode_event)(const __uint32_t *raw, channel_event_t *decoded);
} module_t;
```

Before I got cracking on that I [fixed a couple of IDE warningsq](https://github.com/richardjwild/arctracker/commit/974cd82708c1d867d6f5e46d6079738db35d8ab0) that were bugging me.

That is defined in `arctracker.h` and so it is globally visible. Why is `default_channel_stereo` an array of `unsigned char`? Why are two fields defined as arrays of `__uint8_t`? Because of the file formats, but these types were inappropriate for the playroutine, so I decided to convert these when reading the files into formats that are appropriate for the playroutine.

I began by [altering four fields](https://github.com/richardjwild/arctracker/commit/7e5bf5cf4644fee23a3c61ef1e39bb766541ec5c) defined as `__uint32_t` in the `sample_t` struct to define them as simple `int`s instead, and altered the code reading the file to convert these properly. I then changed the `code` field in the `effect_t` struct and the `note` and `sample` fields in `channel_event_t` which were all defined as `__uint8_t` to be `int`s instead, which only required [minimal code changes](https://github.com/richardjwild/arctracker/commit/b673011c604c4ac21341ae6146fb59af7d70e95c) to achieve. As an aside, I was doing this work sitting on a Eurostar train going through the channel tunnel. I was slightly amused to think that I was writing C under the sea.

[[Previous: Sequencing|Sequencing]] |