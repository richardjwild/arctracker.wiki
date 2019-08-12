The code for dealing with audio output was in pretty good shape by now, and probably past the point of diminishing returns where the effort of further refactoring is not worth the benefit it yields. It was time to turn my attention to other parts of the codebase. But first, I [removed the SIGINT handler code](https://github.com/richardjwild/arctracker/commit/d2d4a931c346fdf92a705f93e17a02377e506367) because it was making things worse, not better: sometimes interrupting the program would leave it still running, and you would be forced to send SIGKILL instead. I didn't understand the bug but it was clearly better before I put the code in, so I took it out again.

I decided to tackle the `get_new_note` function next because I could see some duplicated code in there, although it needed a bit of rearrangement to make the duplication apparent. First I [inverted the sense of an if statement](https://github.com/richardjwild/arctracker/commit/94ad57a665dedeff99bf9b3654c2da356fc375fd) because nowadays I prefer conditions to test whether something _is_ true rather than whether it is _not_ true, I find this aids comprehension. Then I [removed some more absurd pointer arithmetic](https://github.com/richardjwild/arctracker/commit/85578aa6cf702f8659b74d43de472758325c4cac) and replaced it with an array lookup. This yielded the benefit that the code was dealing with an actual `sample_details` struct instead of a pointer to a `sample_details` struct. Next I did [the same thing](https://github.com/richardjwild/arctracker/commit/fbfdfa866b0e9ec262f71f3ee03ac75f64892c76) with a pointer to the array of sample periods.

There was some code that really confused me:
```
p_current_voice->note_currently_playing += (13 - sample.note);
```
For the life of me I couldn't figure out what that was supposed to do. I had to consult the [Desktop Tracker manual](http://www.tribbeck.com/software/sonor/dtt/manual/main.html) which, thankfully, is still preserved on Jason Tribbeck's home page, to discover that `sample.note` there is a transpose value that can be applied to the samples, to be used as a correction if they weren't all sampled at the same pitch. (Tracker did not have this feature). I [rearranged the logic](https://github.com/richardjwild/arctracker/commit/463c106d2a3a31f928b0afe34ba76fa8a6b0501f) so that I could rename the `note` field to `transpose` and simply add the value to note being triggered by the event. The `transpose` field also gave me to opportunity to [simplify the code that calculated sample periods](https://github.com/richardjwild/arctracker/commit/8fabc99735c0c5e28e12aefb66fb611460b2129d?diff=unified) (I should really have split that change up into more than one commit).

Once again I [inverted the sense of an if statement](https://github.com/richardjwild/arctracker/commit/510fc4bd1ca276a3aa59f85bee64e51a4de0e92f?diff=split) with an eye to exposing yet more code duplication, and I noticed the conversion of a Desktop Tracker gain to a Tracker one [could be simplified](https://github.com/richardjwild/arctracker/commit/9cf01d82cc716be61857760b454d1037c36ad0cc). This refactoring made it possible for me to [group together all the Desktop Tracker and Tracker-related code](https://github.com/richardjwild/arctracker/commit/5f6c05d96ba0378bec999cfd1f042e045b41105c) in one `if` statement rather than several. I also [extracted a function](https://github.com/richardjwild/arctracker/commit/78332c7cfe7ebe3462472e266a4481c40b530429) to determine whether a sample repeats or not, which reduced the amount of code inside the Tracker/Desktop Tracker `if` block.

Now, the number of `if` blocks in `set_new_note` was a clear indication that this function had too many responsibilities, so I [extracted a set_portamento_target](https://github.com/richardjwild/arctracker/commit/6d00f0d696ac03c253b5f78b7499313938bb8017) function, because a tone portamento command was really a different thing to a note-on event, and it made little sense to handle it in the same function. The code that determines which of these two things was happening thus kicked out to the calling function. Having done so, I immediately noticed that the [event parameter did not need to be a pointer](https://github.com/richardjwild/arctracker/commit/3442673edece89d0580bf32195f8fe494d659691) and the periods pointer argument could be made const as well. I then did a [very similar clean-up](https://github.com/richardjwild/arctracker/commit/f84ee1059869e8b50ff06c2c3783e06b4d0de0e7) of the `get_new_note` function signature, and renamed the parameters because I hated all these `p_` prefixes on the names.

I then [renamed get_new_note](https://github.com/richardjwild/arctracker/commit/1d1284581f546f5d53e0a0fde932f4037d5fc0ee) set `set_new_note` although this change was not going to last long, because in the [very next commit](https://github.com/richardjwild/arctracker/commit/7f3e322e3ed33255e88f5b3e338084631f95011d) I renamed it again to `trigger_new_note`. I was groping my way towards what the _real_ purpose of this function ought to be.

There remained [one more bit of curious logic](https://github.com/richardjwild/arctracker/commit/e93ab03b68d6a6fbeae16d71bf9891eee911b781) where it would silence the channel if the note-on event referred to an empty sample slot. It's likely this was some undocumented behaviour of one of the old SoundTrackers that someone repurposed as a note-off command in one of their songs. (Why they didn't use a `C00` command to set the volume to zero like everybody else does, I have no idea). Now we all have to implement the same behaviour in order to stay compatible. (Obviously, the only reason I know about this is because I have one modfile in my possession that does this). Anyway, I kicked this logic up to the calling function as well.

I then [cleaned up the trigger_new_note function](https://github.com/richardjwild/arctracker/commit/b88acaf2426e563f0f52935001e2957b879f1a1c). By the time I was done with it, it looked like this:
```
void trigger_new_note(
		current_event event,
		sample_details sample,
		channel_info *voice,
		unsigned int *periods,
		module_type p_module_type)
{
	voice->channel_playing = true;
	voice->sample_pointer = sample.sample_data;
	voice->phase_accumulator = 0.0;
	voice->repeat_offset = sample.repeat_offset;
	voice->repeat_length = sample.repeat_length;
	voice->arpeggio_counter = 0;
	voice->note_currently_playing = event.note + sample.transpose;
	voice->period = periods[voice->note_currently_playing];
	voice->target_period = voice->period;
	voice->sample_repeats = sample_repeats(sample, p_module_type);
	voice->sample_length = voice->sample_repeats
			? sample.repeat_offset + sample.repeat_length
			: sample.sample_length;
	voice->gain = p_module_type == TRACKER
			? sample.volume
			: (sample.volume * 2) + 1;
}
```
While I was doing this I noticed that the `repeat_offset` field in the `voice_info` struct was not actually used for anything, so [I deleted it](https://github.com/richardjwild/arctracker/commit/7667af5c3530e1d2f64b986925588b0535e8d0ca). I also [renamed sample_length to sample_end](https://github.com/richardjwild/arctracker/commit/5d5e1555870696a230e6eb988bea28996ef8eac8) to disambiguate it from the similarly named field in the `sample_info` struct.

I felt the time was right now for a [grand renaming of types](https://github.com/richardjwild/arctracker/commit/2f6a433fdb1b7e83ffc13fb4c77e0f0481715120) which I had been itching to do for a while. Another thing I had been itching to do was to remove that stupid `yn` type [so](https://github.com/richardjwild/arctracker/commit/1da50726448adf769674a896990cc3d39f097ac6) [I](https://github.com/richardjwild/arctracker/commit/2795d2ea74eaa74c01972059be68629cff21e3dd) [did](https://github.com/richardjwild/arctracker/commit/c102e95f7d00102ece4726932a8e2feea19c7cd2) [just](https://github.com/richardjwild/arctracker/commit/e06526c7114257ed41c84af46165d5ad65e83521) [that](https://github.com/richardjwild/arctracker/commit/4d6b44237a3c302afea743c037ee9571d02073a6). Also, the return status was no longer ever set so I [removed it](https://github.com/richardjwild/arctracker/commit/bf6f49efd9fc9bbaefabb7dd7fe3942793393b41) from the `play_module` function.

[[Previous: Fixing Some Bugs|Fixing Some Bugs]] | [[Next: No Special Cases|No Special Cases]]