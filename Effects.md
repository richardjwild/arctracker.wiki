There was only one area of truly awful code left now, which was the code in `play_mod.c` that handled the various effects. It was a massive function called `process_commands` which contained a great big switch statement, and a variable called `bar` among its highlights. The first thing I did was [move the function to a new module](https://github.com/richardjwild/arctracker/commit/07d6e87c0ad2fad012f6b1ff40cbb3c1261bf9e0) that I called `effects.c`. One of the things I disliked was all these `if (on_event)` statements, so I [split the process_command function](https://github.com/richardjwild/arctracker/commit/bb5648cee9028905b979fb04733aa659cd697afc) into two, one to perform actions that should only happen when the clock has ticked to a new event, and the other to perform actions that should happen on every tick.

I then extracted separate functions for each effect [here](https://github.com/richardjwild/arctracker/commit/df3ff442ffa19eb16497b798a78fdaa47727d037) and [here](https://github.com/richardjwild/arctracker/commit/5247443468e52caf37ba528904e1a8c206c63c06) so that the two functions now looked like this:

```
void handle_effects_every_tick(channel_event_t *event, voice_t *voice)
{
    for (int i = 0; i < MAX_EFFECTS; i++)
    {
        effect_t effect = event->effects[i];
        if (effect.command == VOLUME_SLIDE_UP)
            volume_slide_up(voice, effect.data);
        else if (effect.command == VOLUME_SLIDE_DOWN)
            volume_slide_down(voice, effect.data);
        else if (effect.command == VOLUME_SLIDE)
            volume_slide_combined(voice, effect.data);
        else if (effect.command == PORTAMENTO_UP)
            portamento_up(voice, effect.data);
        else if (effect.command == PORTAMENTO_DOWN)
            portamento_down(voice, effect.data);
        else if (effect.command == TONE_PORTAMENTO)
            target_portamento(voice, effect.data);
        else if (effect.command == ARPEGGIO)
            arpeggiate(voice, effect.data);
    }
}

void handle_effects_on_new_event(channel_event_t *event, voice_t *voice)
{
    for (int i = 0; i < MAX_EFFECTS; i++)
    {
        effect_t effect = event->effects[i];
        if (effect.command == SET_VOLUME_TRACKER)
            set_volume_tracker(voice, effect.data);
        else if (effect.command == SET_VOLUME_DESKTOP_TRACKER)
            set_volume_desktop_tracker(voice, effect.data);
        else if (effect.command == SET_TEMPO)
            set_tempo(effect.data);
        else if (effect.command == SET_TRACK_STEREO)
            set_voice_panning(voice, effect.data);
        else if (effect.command == BREAK_PATTERN)
            break_to_next_position();
        else if (effect.command == JUMP_TO_POSITION)
            jump_to_position(effect.data);
        else if (effect.command == SET_TEMPO_FINE)
            set_tempo_fine(effect.data);
        else if (effect.command == PORTAMENTO_FINE)
            portamento_fine(voice, effect.data);
        else if (effect.command == VOLUME_SLIDE_FINE)
            volume_slide_combined(voice, effect.data);
    }
}
```

Notice I had also replaced the switch statement with multi-branched if statements. The reason was because neither switch would be exhaustive (having cases for all the enum values) and the IDE would warn me about this, so I dispensed with it.

There were a few magic numbers in the code, so [I extracted macro definitions](https://github.com/richardjwild/arctracker/commit/0abd7d8897cb191e9a9ae5780e90f3df8a241857) for the maximum and minimum gain values, and then I [simplified the volume slide commands](https://github.com/richardjwild/arctracker/commit/261f2c540c10dfb8c0d9e77ad8c4383b7eadb8ef) having had my attention drawn in that direction.

In a similar fashion I [refactored the tone portamento code](https://github.com/richardjwild/arctracker/commit/d9db67d00c7fc5ba34ddd5b9ed676296909ad42f), and then I went and [gave some simplifying treatment](https://github.com/richardjwild/arctracker/commit/fc42f9f1fe7f94bca5bfb2f0be7071550aa8f6c6) to the arpeggio command. I also decided to [turn the out_of_range function into a macro](https://github.com/richardjwild/arctracker/commit/37344d3ad06868af0c5b3127874dc69b6132cef8).

[[Previous: Decoupling|Decoupling]] | [[Next: Finished! But...Not Really|Finished! But...Not Really]]