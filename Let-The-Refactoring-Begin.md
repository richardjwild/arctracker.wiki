There was a lot that I perceived wrong with this codebase, the most serious failings being (but by no means the only ones):
1. Huge functions
1. Long argument lists
1. Code being switched on/off all over the place with `#ifdef` directives
1. Functions returning error codes everywhere, obscuring their intent
1. Generally poor naming
1. All code contained in four large files

So I decided to pick on the function named `initialise_phase_incrementor_values` in `initialise.c` to begin with, because on the one hand it was quite small and easy to understand, and on the other hand it still exhibited a number of the failings noted above:

```
return_status initialise_phase_incrementor_values (
	long **p_phase_incrementors,
	unsigned int *p_periods,
	long p_sample_rate)
{
	return_status retcode = SUCCESS;
	int period;
	long *phase_incrementors_ptr;

	if ((*p_phase_incrementors = (long *)malloc(2048 * sizeof(long))) == NULL) {
		fprintf(stderr,"Cannot allocate memory for phase incrementors array\n");
		retcode = MEMORY_FAILURE;
	} else {
		phase_incrementors_ptr = *p_phase_incrementors;

		for (period=1; period</*1021*/ 2048; period++) {
			/* don't ask me how this conversion works, I *
			 * copied it from the tracker player source */
			*phase_incrementors_ptr = (3575872.0/((double)period * (double)p_sample_rate)) * 60000.0;
			phase_incrementors_ptr++;
		}
	}

	return (retcode);
}
```

The biggest problem here is that the function returns an error code, when really its job is to return an array of phase increments. I want it to return the array directly, but instead it is forced to accept a pointer to a pointer (`long **p_phase_incrementors`) in order to pass its return value back. I hate that. The point of the error code is to communicate that `malloc` failed, but if that happens then the only thing the program can do is bomb out. Surely we should just bomb out instead. But the first thing I decided to fix is the `phase_incrementors_ptr` variable. Why on earth did I do that, instead of simply treating it as an array?

[So I did that.](https://github.com/richardjwild/arctracker/commit/922872442c9a96c5cbbe401635489404d4f01396)

The next thing I did was [remove all the comments](https://github.com/richardjwild/arctracker/commit/a03093d09929c2c2ede332fc3e5bcc5e6853a4c5). I was particularly concerned by the one that said:

```
/* don't ask me how this conversion works, I *
 * copied it from the tracker player source */
```

Well if I don't know, who else is going to? So I determined to try to make sense of the magic numbers there. But the next thing I did was [break up that if statement](https://github.com/richardjwild/arctracker/commit/3a9a7b4a69adf1a2cf3d50bad0a9b8efee8b05a6) by separating the call to `malloc()` from the check for success. And then for good measure, I [inlined the declaration of the loop counter variable](https://github.com/richardjwild/arctracker/commit/bfdce256a5dd722ce3d93a53a8517f0e0f0b8602) because this isn't the 20th century any more, for heaven's sake.

The next thing I did was [add an error() function](https://github.com/richardjwild/arctracker/commit/a1dec7c56d036728b9634a5d4cde1c67f2713844) that exits the program, so I do not need to return error codes from all my functions any more. This enabled me to [rewrite the signature of initialise_phase_incrementor_values()](https://github.com/richardjwild/arctracker/commit/1b4c1f18c7830bb9825436803c008438fd2c0f9f) to return an array, thus allowing the awkward pointer-to-pointer argument to be removed.

Now it was time to move this function out - one of the main things I wanted to do in this refactoring effort was to break the codebase up into smaller sourcefiles. So I [created a new file resample.c and moved the function into it](https://github.com/richardjwild/arctracker/commit/7451f60c9e69a24d6b26c53aa5cae5cdc8df9112). Why did I call it `resample.c`? I knew that Arctracker used the phase incrementors are for sample rate conversion, in order to play back the samples at different pitches. This is often referred to in audio engineering as [resampling](https://en.wikipedia.org/wiki/Sample-rate_conversion).

Next I [extracted a function to calculate a phase increment](https://github.com/richardjwild/arctracker/commit/84c6c4091e82aa8fbc718b2057e947edcce982a7) and it was at this point I noticed that the `p_periods` argument was not being used at all! So I deleted it.

I took the opportunity next to [rename the hideously named](https://github.com/richardjwild/arctracker/commit/fd9d43c4f3e8fe26b472a6e4392b08206ddb80b3) `initialise_phase_incrementor_values` to `calculate_phase_increments` and also extracted some more constants. It was still bothering me that I did not know what the meaning was of those magic numbers `60000.0` and `3575872.0`, nor why the calculated array has 2047 elements (not 2048 as the code originally implied). But first, I [created a function allocate_array](https://github.com/richardjwild/arctracker/commit/19440cb5ca7e826e45e1eadbb698b509b9727ea7) in a new file `heap.c` and used that instead of calling `malloc` directly. This is because mixing levels of abstraction is one of the principle obstacles to code clarity.

[[Previous: Fixing the Warnings|Fixing the Warnings]]