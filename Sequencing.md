By now the only bad file left was `play_mod.c` which still contained several responsibilities. The next one I decided to tackle was the code dealing with timing and sequencing. The first thing I did was [create a module](https://github.com/richardjwild/arctracker/commit/87152588167ae727e9a3f358b202bc4060ecec87) `clock.c` and in it I defined the following API:

```
void set_clock(int initial_speed, int sample_rate);

void clock_tick();

bool new_event();

void set_speed(int new_speed);

void set_speed_fine(long new_sample_periods_per_tick);
```

I also modified `play_mod.c` to make use of the new `clock_tick`, `new_event` and `set_speed` functions.

[[Previous: Separating the Formats II|Separating the Formats II]] |