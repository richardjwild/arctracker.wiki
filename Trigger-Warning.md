The code for dealing with audio output was in pretty good shape by now, and probably past the point of diminishing returns where the effort of further refactoring is not worth the benefit it yields. It was time to turn my attention to other parts of the codebase. But first, I [removed the SIGINT handler code](https://github.com/richardjwild/arctracker/commit/d2d4a931c346fdf92a705f93e17a02377e506367) because it was making things worse, not better: sometimes interrupting the program would leave it still running, and you would be forced to send SIGKILL instead. I didn't understand the bug but it was clearly better before I put the code in, so I took it out again.

I decided to tackle the `get_new_note` function next because I could see some duplicated code in there, although it needed a bit of rearrangement to make the duplication apparent. First I [inverted the sense of an if statement](https://github.com/richardjwild/arctracker/commit/94ad57a665dedeff99bf9b3654c2da356fc375fd) because nowadays I prefer conditions to test whether something _is_ true rather than whether it is _not_ true, I find this aids comprehension. Then I [removed some more absurd pointer arithmetic](https://github.com/richardjwild/arctracker/commit/85578aa6cf702f8659b74d43de472758325c4cac) and replaced it with an array lookup. This yielded the benefit that the code was dealing with an actual `sample_details` struct instead of a pointer to a `sample_details` struct. Next I did [the same thing](https://github.com/richardjwild/arctracker/commit/fbfdfa866b0e9ec262f71f3ee03ac75f64892c76) with a pointer to the array of sample periods.

There was some code that really confused me:
```
p_current_voice->note_currently_playing += (13 - sample.note);
```

[[Previous: Fixing Some Bugs|Fixing Some Bugs]] |