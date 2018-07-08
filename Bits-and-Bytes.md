Following on from the previous effort, I wasn't very happy with the code in the `pianola_roll` function, specifically this part:

```
            printf(
                    "%s %c%c%X%X | ",
                    notes[event.note],
                    alphanum[event.sample],
                    alphanum[event.effects[0].code + 1],
                    (event.effects[0].data >> 4) & 0xf,
                    event.effects[0].data & 0xf);
```

so I [refactored it](https://github.com/richardjwild/arctracker/commit/f4fd7a65072f76ee4f117c1730f21fd227aa1707) to this:

```
            channel_event_t event = line[track];
            effect_t first_effect = event.effects[0];
            printf(
                    "%s %c%c%X%X | ",
                    notes[event.note],
                    alphanum[event.sample],
                    alphanum[first_effect.code + 1],
                    high_nybble(first_effect.data),
                    low_nybble(first_effect.data));
```

which involved extracting two functions:


```
static inline
int low_nybble(const __uint8_t octet)
{
    return octet & 0xf;
}

static inline
int high_nybble(const __uint8_t octet)
{
    return (octet >> 4) & 0xf;
}
```

[[Previous: Console|Console]] |