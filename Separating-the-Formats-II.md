Previously I had created two separate modules to handle the two file formats, `tracker_module.c` and `desktop_tracker_module.c`. I figured that, given these files are new, I should polish them into satisfactory shape before moving on to the next thing. The `tracker_module.c` code was not in all that bad a state, but `desktop_tracker_module.c` was very messy. Nevertheless, I started with `tracker_module.c`, the first thing I did was refactor the `get_samples` function because I was not a fan of the combined assignment and comparison:

```
sample_t *sample;
if ((sample = get_sample_info(chunk_address, array_end)) != SAMPLE_INVALID)
```

Because of the separate variable declaration this wasn't even saving me a line of code, so [I changed it to](https://github.com/richardjwild/arctracker/commit/00de10520f5b73561638b59285b8bddc7f7dd2f1)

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

[[Previous: Bits and Bytes|Bits and Bytes]] |