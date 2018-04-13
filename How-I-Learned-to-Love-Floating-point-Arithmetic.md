Before I embarked on this, first I did a [little bit of refactoring](https://github.com/richardjwild/arctracker/commit/0d372454756b77c2de098ebc43d9fcb85d786837) in the `resample` function. I am not a fan these days of blank lines inside a method or function; if it needs breaking up then it needs breaking up, if you get my meaning.

Moving on, there was this code in `increment_phase_accumulator` which had initially caused me some confusion:

```
voice->phase_acc_fraction += phase_increments[voice->period];
voice->phase_accumulator += phase_increments[voice->period];
voice->phase_accumulator += voice->phase_acc_fraction >> 16;	
voice->phase_acc_fraction -= (voice->phase_acc_fraction >> 16) << 16;
```

Eventually I figured out that it was performing fixed-point arithmetic: the phase accumulator was not an integral value at all; the phase increment was scaled up to give precision accurate to 1/65536, and the phase accumulator was separated into "whole number" and "fraction" parts.

This is really silly. In this codebase I noticed a common theme of "optimisation" running through it: you could also see it exhibited in the widespread use of pointer arithmetic in place of array indices, as I noted earlier. For some reason, I used to believe that this:

```
char *some_array_ptr = some_array;
some_array_ptr += array_index;
char value = *some_array_ptr;
```

was more efficient than this:

```
char value = some_array[array_index];
```

In retrospect this belief seems highly dubious. Worse, the first version of the code is much less clear than the second version. The use of fixed-point arithmetic in favour of floating-point is another example of highly dubious optimisation. What was appropriate in ARM assembly language in the early 1990s on an Acorn Archimedes is not necessarily appropriate in C on a Core i7 in 2018. So I resolved to [replace the fixed-point arithmetic](https://github.com/richardjwild/arctracker/commit/ee0f87aaa0c63b76ad737df7fd36b8b98db76379) with floating-point, which enabled me to delete the `phase_acc_fraction` struct member, and also simplified `increment_phase_accumulator` to the point where I was confident that it could be inlined along with two other functions in `resample.c`.

I then did a [bit more refactoring](https://github.com/richardjwild/arctracker/commit/efcd1942eac15aa37aca3f40259adcd47f1f4a3e) which involved me eliminating that `increment_phase_accumulator` function entirely because I felt its meaning was quite clear anyway. Finally, I [declared parameters constant](https://github.com/richardjwild/arctracker/commit/0522a4426cf4eca1fcc8589ad753cf24112e681c) wherever I could.

[[Previous: Removing Pointless Features|Removing Pointless Features]] | [[Next: Separating Out the Mixing|Separating Out the Mixing]]