Previously I had created two separate modules to handle the two file formats, `tracker_module.c` and `desktop_tracker_module.c`. I figured that, given these files are new, I should polish them into satisfactory shape before moving on to the next thing. The `tracker_module.c` code was not in all that bad a state, but `desktop_tracker_module.c` was very messy. Nevertheless, I started with `tracker_module.c`, the first thing I did was refactor the `get_samples` function because I was not a fan of the combined assignment and comparison:

```
sample_t *sample;
if ((sample = get_sample_info(chunk_address, array_end)) != SAMPLE_INVALID)
```

Because of the separate variable declaration this wasn't even saving me a line of code, so [I changed it](https://github.com/richardjwild/arctracker/commit/00de10520f5b73561638b59285b8bddc7f7dd2f1) to:

```
sample_t *sample = get_sample_info(chunk_address, array_end);
if (sample != SAMPLE_INVALID)
```

The function had a similar thing going on in its `while` loop:

```
void *chunk_address;
while ((chunk_address = search_tff(array_start, array_end, SAMP_CHUNK, chunks_found + 1)) != CHUNK_NOT_FOUND
       && chunks_found < NUM_SAMPLES)
```

which is truly hideous, so that got rewritten as well:

```
void *chunk_address = search_tff(array_start, array_end, SAMP_CHUNK, chunks_found + 1);
while (chunk_address != CHUNK_NOT_FOUND && chunks_found < NUM_SAMPLES)
{
    ...
    chunk_address = search_tff(array_start, array_end, SAMP_CHUNK, chunks_found + 1);
}
```

The cost of that change was an extra call to `search_tff` at the end of the loop, but on balance I felt it was worth it.

Staying in the same function, I noticed that the `chunk_length` variable was never used, [so I deleted it](https://github.com/richardjwild/arctracker/commit/2bb02805ab6cea600cdff165148aa6c393dfe408), but at the same time I observed that I could replace the incremented 'occurrence' argument to `search_tff` with a literal `1` if I instead incremented the 'array start' argument:

```
chunk_address = search_tff(chunk_address + CHUNK_SIZE, array_end, SAMP_CHUNK, 1);
```

That made me wonder if every invocation of `search_tff` could be changed so that the `occurrence` argument became redundant. A quick usage analysis showed that in almost every case the argument was passed a literal `1`, and the only counter-example was in `get_patterns` so [that received the same treatment](https://github.com/richardjwild/arctracker/commit/9f94c926f5c19fcd587fbfe6334c0996992af707). That enabled me to [remove the occurrence argument altogether](https://github.com/richardjwild/arctracker/commit/8be450862a52722f0db6284982f638e095838b55) which also allowed a nice simplification of the `search_tff` code.

This bit of code bothered me with its magic number:

```
*(patterns++) = chunk_address + 8;
```

The reason for the 8 is that a chunk id takes 4 bytes and is followed by the length of the chunk data which also takes 4 bytes, so the beginning of the chunk data is 8 bytes after the start of the chunk id. I [decided to call](https://github.com/richardjwild/arctracker/commit/57614ef22a43e119a7d549d8424c2d5bd1ae7a01) this combined length the `CHUNK_HEADER_LENGTH` and also renamed the `CHUNK_SIZE` constant to `CHUNK_ID_LENGTH` because it was more clear this way what it meant.

While I was on an eliminate-magic-numbers tear, I noticed these:

```
memcpy(&sample->default_gain, chunk_address + CHUNK_HEADER_LENGTH, 4);
```

which led me to the fact that the `default_gain`, `sample_length`, `repeat_offset` and `repeat_length` fields in the `sample_t` structure were all declared as type `long`, and more weirdly still the `transpose` field was an `unsigned char`. So I [changed the types](https://github.com/richardjwild/arctracker/commit/33d6e12df184145ea7081a1383453f9116139bd8) of all these fields to ones that made the sizes of these fields explicit. While doing this I noted that three of the fields, `period`, `sustain_start` and `sustain_end` were unused. I figured that these probably came from the Desktop Tracker file format, because the Tracker format certainly does not have them. As I mentioned above, the Desktop Tracker file reading code was in a poor state - it was all one big monolithic function - so it was time to take a deep breath and start doing something about it.

Since I was looking at the sample struct I went straight to the code that populated it:

```
for (i = 0; i < module.num_samples; i++)
{
    module.samples[i].transpose = 26 - *(unsigned char *) tmp_ptr++;
    unsigned char sample_volume = *(unsigned char *) tmp_ptr;
    module.samples[i].default_gain = (sample_volume * 2) + 1;
    tmp_ptr += 3;
    memcpy(&(module.samples[i].period), tmp_ptr, 4);
    tmp_ptr += 4;
    memcpy(&(module.samples[i].sustain_start), tmp_ptr, 4);
    tmp_ptr += 4;
    memcpy(&(module.samples[i].sustain_length), tmp_ptr, 4);
    tmp_ptr += 4;
    memcpy(&(module.samples[i].repeat_offset), tmp_ptr, 4);
    tmp_ptr += 4;
    memcpy(&(module.samples[i].repeat_length), tmp_ptr, 4);
    tmp_ptr += 4;
    memcpy(&(module.samples[i].sample_length), tmp_ptr, 4);
    tmp_ptr += 4;
    strncpy(module.samples[i].name, tmp_ptr, MAX_LEN_SAMPLENAME_DSKT);
    tmp_ptr += MAX_LEN_SAMPLENAME_DSKT;
    memcpy(&foo, tmp_ptr, 4);
    module.samples[i].sample_data = file.addr + foo;
   tmp_ptr += 4;
}
```

Unlike Tracker with its "chunky" file format, Desktop Tracker has a simpler [fixed file format](http://www.tribbeck.com/software/sonor/dtt/manual/appx_f.html), meaning that with the exception of the song sequence, patterns, and samples, which are variable, everything else in the file is always at a fixed offset. This makes it amenable to using a C struct to model the layout, so [I constructed a structure](https://github.com/richardjwild/arctracker/commit/61d7c200c13a544d753dfe7da1d61be17d926bee?diff=unified) to model the sample info and used it to extract the data:


```
typedef struct
{
    __uint8_t note;
    __uint8_t volume;
    __uint16_t unused;
    __uint32_t period;
    __uint32_t sustain_start;
    __uint32_t sustain_end;
    __uint32_t repeat_offset;
    __uint32_t repeat_length;
    __uint32_t sample_length;
    char name[MAX_LEN_SAMPLENAME_DSKT];
    __uint32_t sample_data;
} file_sample_t;
```

This enabled me to [delete the unused fields](https://github.com/richardjwild/arctracker/commit/09983babc313def4ddb26eb903411f6a9ec3a055) in the `sample_t` structure without worrying about the loss of information, because it was documented in the `file_sample_t` struct. Should I or someone else ever want to implement these features, whatever they are, they can do so. I then [extracted a function](https://github.com/richardjwild/arctracker/commit/4bc3360734651b1ebd80220ee311c836e841cb5c) to complete the cleanup of this bit of the code. I had to declare it as `static` so that it did not clash with the similarly-named function in the `tracker_module.c` file.

Now that I had a strategy for handling the fixed-format file, I [created another struct](https://github.com/richardjwild/arctracker/commit/aec084369372e94846359e24e1329d45101dbfca) to model the remaining fixed-position data fields in the file:

```
typedef struct
{
    __uint32_t identifier;
    char name[MAX_LEN_TUNENAME_DSKT];
    char author[MAX_LEN_AUTHOR_DSKT];
    __uint32_t flags;
    __uint32_t num_channels;
    __uint32_t tune_length;
    __uint8_t initial_stereo[8];
    __uint32_t initial_speed;
    __uint32_t restart;
    __uint32_t num_patterns;
    __uint32_t num_samples;
} dtt_file_format_t;
```

Having done that, I then [extracted another function](https://github.com/richardjwild/arctracker/commit/bf9590b16a26fc6cc0d33e60d8521d65a28dea73) to populate the `module_t` struct with the fixed-format data from the file. This left the tune sequence and the patterns left to do. The sequence followed straight on from the fixed-format data so I had the cunning plan of [tacking a field to the end](https://github.com/richardjwild/arctracker/commit/190e0a3c8bd4c7e651bbe321ec407bf1f4e2dfe8) of the `dtt_file_format_t` struct, knowing that the actual sequence would extend beyond the end of the struct, but using the field to mark the beginning of the sequence. This seemed like it was going to work, until I realised that it would make the calculation of the pointer marking the beginning of the pattern pointers [so I undid it](https://github.com/richardjwild/arctracker/commit/6a3b079fa71b7b5c6c1a049199b6f4ea1b741ae2).

The next thing was the aforementioned [pointers to the patterns](https://github.com/richardjwild/arctracker/commit/3f78aa9e5cf8a6b4531e356fae1315c89358d8d7). The `align_to_word` function did not work at this stage but I did not know it yet because the tune I was testing with just happened to have a song sequence length that was a multiple of 4. I noticed the problem and fixed it in [the next commit](https://github.com/richardjwild/arctracker/commit/db7f3b3c9f8f48116632d057468d9d481ae0e95a) where I also copied the array of pattern lengths across.

At last I was able to [get rid of that ghastly tmp_ptr](https://github.com/richardjwild/arctracker/commit/2f58ff0945ae8625be0c00ca822af870d7f62db5) variable. I then [extracted a function](https://github.com/richardjwild/arctracker/commit/d04a3f7daf594c4dcc0d227c5286520f111ad07f) that copied the sequence, and made `align_to_word` into a macro. (The macro had a bug in it which I later discovered and [fixed it here](https://github.com/richardjwild/arctracker/commit/f7bacb8b2a168160409c377fa83fc19655ed6372)). On the subject of getting rid of things, I realised that it was inappropriate and unnecessary to use `search_tff` to find the "DskT" identifier at the beginning of the file. It isn't a chunk, and it's not necessary to search for it: it's either at the beginning of the file, or the file isn't a Desktop Tracker module. So [I replaced it with a simply memcmp](https://github.com/richardjwild/arctracker/commit/ff7c8b77f0014b847a8346f96fc3fb289a1bbe0f) which permitted me to move the `search_tff` function from `read_mod.c` and place it in `tracker_module.c`, which is where it had always belonged really.

To do a final cleanup, I [created a macro to determine whether an event had multiple effects or one effect](https://github.com/richardjwild/arctracker/commit/d8c6cb080fefc8e3944071b1d3ce2b9f02ef019d) and also renamed the `file_sample_t` struct `dtt_sample_format_t` to be more consistent with the naming of the `dtt_file_format_t` structure. Lastly, [I did a quick autoformat](https://github.com/richardjwild/arctracker/commit/6c8a4d0803d3babe8cdc1439d4d6afd91c519799) of `desktop_tracker_module.c` and I called it done.

[[Previous: Bits and Bytes|Bits and Bytes]] | [[Next: Sequencing|Sequencing]]