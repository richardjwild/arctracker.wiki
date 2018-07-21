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

I began by [altering four fields](https://github.com/richardjwild/arctracker/commit/7e5bf5cf4644fee23a3c61ef1e39bb766541ec5c) defined as `__uint32_t` in the `sample_t` struct to define them as simple `int`s instead, and altered the code reading the file to convert these properly. This resulted in a bit of code duplication, which I resolved to fix later. But next I changed the `code` field in the `effect_t` struct and the `note` and `sample` fields in `channel_event_t` which were all defined as `__uint8_t` to be `int`s instead, which only required [minimal code changes](https://github.com/richardjwild/arctracker/commit/b673011c604c4ac21341ae6146fb59af7d70e95c) to achieve. (As an aside, while I was doing this work I was sitting on a Eurostar train going through the channel tunnel. I found it slightly amusing that I was writing C under the sea).

Next, I [changed the default_channel_stereo](https://github.com/richardjwild/arctracker/commit/295c3651f13c946bdc3d88c563519fed84270ab9) field in `module_t` that was defined as an array of `unsigned char` to define it as an array of `int` instead, and while I was at it I renamed it to `initial_panning` which I found less cumbersome. This required a bit of coding to effect the conversion, and identical functions were added to `tracker_module.c` and `desktop_tracker_module.c` to handle it. The apparent duplication bothered me somewhat, but I reasoned that the duplication was because the file formats happened to be similar in this regard, and that this was a coincidence rather than genuine duplication, so I left it as it was.

I then [changed the sequence field](https://github.com/richardjwild/arctracker/commit/f7e8688275f565d4c22eadd17e8d8d9ab7576761) in `module_t` to be similarly defined as an array of `int` and put the necessary code to convert the arrays in `tracker_module.c` and `desktop_tracker_module.c`. This meant both files now had multiple functions that were basically the same, and this was genuine duplication. I decided to fix that, but not yet. Instead, I [applied the same treatment](https://github.com/richardjwild/arctracker/commit/4871a5da724ea645a54e3a166fe4477512f0d1e0) to the `pattern_lengths` array, but this time rather than add yet another method in both modules, I deleted the existing `initial_panning` and `get_sequence` functions and replaced both with a generalised `convert_int_array` function:

```
static int *convert_int_array(__uint8_t *unsigned_bytes, int num_elements)
{
    int *int_array = allocate_array(num_elements, sizeof(int));
    for (int i = 0; i < num_elements; i++)
        int_array[i] = unsigned_bytes[i];
    return int_array;
}
```

Finally, [removed the duplication](https://github.com/richardjwild/arctracker/commit/c5ed7de6ca7ddf1e8281d8989cc46c5c1e506f78) I had referred to earlier in `tracker_module.c` by adding a generalised function `read_word` that took a memory address referenced by a `__uin32_t` pointer, and returned the contents of the memory as an `int`:

```
int read_word(__uint32_t *address)
{
    __uint32_t value;
    memcpy(&value, address, sizeof(__uint32_t));
    return value;
}
```

With this done, the main structures were now free of details specific to the module formats, apart from things that could be reasonably assumed to be common to everything. Those things being the effect `data` and the encoded event data:

```
typedef struct
{
    char name[MAX_LEN_SAMPLENAME];
    int default_gain;
    int sample_length;
    bool repeats;
    int repeat_offset;
    int repeat_length;
    int transpose;
    void *sample_data;
} sample_t;

typedef struct
{
    int code;
    command_t command;
    __uint8_t data;
} effect_t;

typedef struct
{
    int note;
    int sample;
    effect_t effects[4];
} channel_event_t;

typedef struct
{
    char *format;
    char name[MAX_LEN_TUNENAME];
    char author[MAX_LEN_AUTHOR];
    int num_channels;
    int *initial_panning;
    int initial_speed;
    int tune_length;
    int num_patterns;
    int num_samples;
    sample_t *samples;
    int *sequence;
    void *patterns[NUM_PATTERNS];
    int *pattern_lengths;
    size_t (*decode_event)(const __uint32_t *raw, channel_event_t *decoded);
} module_t;
```

[[Previous: Sequencing|Sequencing]] | [[Next: Effects|Effects]]