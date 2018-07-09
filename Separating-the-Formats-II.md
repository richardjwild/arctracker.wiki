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

which led me to the fact that the `default_gain`, `sample_length`, `repeat_offset` and `repeat_length` fields in the `sample_t` structure were all declared as type `long`, and more weirdly still the `transpose` field was an `unsigned char`. So I [changed the types](https://github.com/richardjwild/arctracker/commit/33d6e12df184145ea7081a1383453f9116139bd8) of all these fields to ones that made the sizes of these fields explicit. While doing this I noted that three of the fields, `period`, `sustain_start` and `sustain_end` were unused. I figured that these probably came from the Desktop Tracker file format, because the Tracker format certainly does not have them. As I mentioned above, the Desktop Tracker file reading code was in a poor state - it was all one big monolithic function - so it was time to take a deep breath and start dealing with it.

[[Previous: Bits and Bytes|Bits and Bytes]] |