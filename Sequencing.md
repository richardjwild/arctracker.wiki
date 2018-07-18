By now the only bad file left was `play_mod.c` which still contained several responsibilities. The next one I decided to tackle was the code dealing with timing and sequencing. The first thing I did was [create a module](https://github.com/richardjwild/arctracker/commit/87152588167ae727e9a3f358b202bc4060ecec87) `clock.c` and in it I defined the following API:

```
void set_clock(int initial_speed, int sample_rate);

void clock_tick();

bool new_event();

void set_speed(int new_speed);

void set_speed_fine(long new_sample_periods_per_tick);
```

I also modified `play_mod.c` to make use of the new `clock_tick`, `new_event` and `set_speed` functions. Then, I [added support for fine tempo](https://github.com/richardjwild/arctracker/commit/23bbb9fe6cba63b4f09ae419b853f7b01ac2858a) and renamed the `set_speed_fine` function to `set_ticks_per_second` once I had figured out that was what it really does. Essentially, the real tempo, which is events per second, is a function of (a) the ticks per event, and (b) the ticks per second. The old 'set speed' effect changes value (a), and the Desktop Tracker 'set fine tempo' effect changes value (b). Having started down this path, I then went and [renamed pretty much all the things](https://github.com/richardjwild/arctracker/commit/330b83002128e10f64a699c0831985aaed4632d2) in `clock.h` to better represent what I think they all do.

I then [created yet another new module](https://github.com/richardjwild/arctracker/commit/2ddf580681fce48b80f6f880849e6aa7e5765e53) called `sequence.c` which implemented the following interface:

```
void initialise_sequence(module_t *module);

int song_position();

int pattern_position();

void next_event();

void *pattern_line();

void advance_pattern_line(size_t bytes);

bool looped_yet();
```

The code in `next_event` was a little bit messy, but I decided to make it work first. It was basically a slightly cleaned-up lift of the existing code:

```
void next_event()
{
    int current_pattern = sequence[position_in_sequence];
    int pattern_length = pattern_lengths[current_pattern];
    position_in_pattern += 1;
    if (position_in_pattern == pattern_length)
    {
        position_in_sequence += 1;
        position_in_pattern = 0;
        if (position_in_sequence == tune_length)
        {
            position_in_sequence = 0;
            looped = true;
        }
        int next_pattern = sequence[position_in_sequence];
        pattern_line_ptr = patterns[next_pattern];
    }
}
```

That was quite an aggressive refactor, but I managed to get it to work surprisingly easily. I then [made the new module handle break and jump commands](https://github.com/richardjwild/arctracker/commit/c207171f3f9c4a08506d394c030c56e463c1c71b) by adding `break_to_next_position` and `jump_to_position` functions. As usual, the existing names were bugging me, so I [renamed the get_current_pattern_line function](https://github.com/richardjwild/arctracker/commit/0f59061b0e1fe243e64d47a76f62219e8ade432c) to `decode_next_events` and had it call the `next_event` function for me. Another thing bugging me was that I had two functions `output_new_position` and `pianola_rolls` that handled writing to the console, so I [wrapped both of them up](https://github.com/richardjwild/arctracker/commit/5d4c664c3dcacf5c00d00441640818d9253eba4a) in a new function called `output_to_console` so that `play_mod` did not need to know about pianola mode or anything like that. Doing so, I forgot that it meant the `if` statements in the `pianola_roll` and `output_new_position` functions were no longer needed, so in the next commit [I deleted them](https://github.com/richardjwild/arctracker/commit/c0960dbd28afd5e8ca0a51bc8aa35c7f0368cbae). I then did [another grand renaming](https://github.com/richardjwild/arctracker/commit/b54fa4f59359048e70597bc3c8ffe87be9534f30) mainly of function parameters. I followed that up with an [autoformat](https://github.com/richardjwild/arctracker/commit/adc73bb4dfcbd8c698af0abac2bcca27c7e99d3a) of `play_mod.c`.

[[Previous: Separating the Formats II|Separating the Formats II]] | [[Next: Decoupling|Decoupling]]