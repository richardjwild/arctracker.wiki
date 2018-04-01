This was the next thing to do, in no small part to eliminate all the noise from the compilation. Most of the warnings were about undefined `__inline` functions. Declaring those functions was always stupid anyway, due to a lack of understanding on my part about how C compilers work. There was never any possibility those huge functions could be inlined, so the first thing I did was [remove them](https://github.com/richardjwild/arctracker/commit/39170f0d975087701107445bc340aa7a2e38618b). That removed a great deal of warnings:

```
~/arctracker$ make arctracker
gcc -g -O2 -c arctracker.c
arctracker.c:22:1: warning: return type defaults to ‘int’ [-Wimplicit-int]
 main(int argc, char *argv[])
 ^~~~
gcc -g -O2 -c initialise.c
gcc -g -O2 -c read_mod.c
read_mod.c: In function ‘validate_modfile’:
read_mod.c:843:55: warning: format ‘%d’ expects argument of type ‘int’, but argument 3 has type ‘long int’ [-Wformat=]
   fprintf(stderr,"Modfile corrupt - number of voices %d invalid\n", p_module->num_channels);
                                                      ~^             ~~~~~~~~~~~~~~~~~~~~~~
                                                      %ld
read_mod.c:858:50: warning: format ‘%d’ expects argument of type ‘int’, but argument 3 has type ‘long int’ [-Wformat=]
   fprintf(stderr,"Modfile corrupt - tune length %d invalid\n", p_module->tune_length);
                                                 ~^             ~~~~~~~~~~~~~~~~~~~~~
                                                 %ld
read_mod.c:863:57: warning: format ‘%d’ expects argument of type ‘int’, but argument 3 has type ‘long int’ [-Wformat=]
   fprintf(stderr,"Modfile corrupt - number of patterns %d invalid\n", p_module->num_patterns);
                                                        ~^             ~~~~~~~~~~~~~~~~~~~~~~
                                                        %ld
read_mod.c:880:58: warning: format ‘%d’ expects argument of type ‘int’, but argument 4 has type ‘long int’ [-Wformat=]
      fprintf(stderr,"Modfile corrupt - sample %d volume %d invalid\n", i, p_sample->volume);
                                                         ~^                ~~~~~~~~~~~~~~~~
                                                         %ld
read_mod.c:885:58: warning: format ‘%d’ expects argument of type ‘int’, but argument 4 has type ‘long int’ [-Wformat=]
      fprintf(stderr,"Modfile corrupt - sample %d length %d invalid\n", i, p_sample->sample_length);
                                                         ~^                ~~~~~~~~~~~~~~~~~~~~~~~
                                                         %ld
read_mod.c:891:58: warning: format ‘%d’ expects argument of type ‘int’, but argument 4 has type ‘long int’ [-Wformat=]
       stderr,"Modfile corrput - sample %d repeat offset %d greater than sample length %d\n",
                                                         ~^
                                                         %ld
       i, p_sample->repeat_offset, p_sample->sample_length);
          ~~~~~~~~~~~~~~~~~~~~~~~                          
read_mod.c:891:88: warning: format ‘%d’ expects argument of type ‘int’, but argument 5 has type ‘long int’ [-Wformat=]
       stderr,"Modfile corrput - sample %d repeat offset %d greater than sample length %d\n",
                                                                                       ~^
                                                                                       %ld
       i, p_sample->repeat_offset, p_sample->sample_length);
                                   ~~~~~~~~~~~~~~~~~~~~~~~                               
gcc -g -O2 -c play_mod.c
play_mod.c: In function ‘initialise_values’:
play_mod.c:262:34: warning: format ‘%d’ expects argument of type ‘int’, but argument 2 has type ‘long int’ [-Wformat=]
   printf("Playing position 1 of %d", p_module->tune_length);
                                 ~^   ~~~~~~~~~~~~~~~~~~~~~
                                 %ld
play_mod.c: In function ‘update_counters’:
play_mod.c:300:32: warning: format ‘%d’ expects argument of type ‘int’, but argument 4 has type ‘long int’ [-Wformat=]
     "%cPlaying position %d of %d ",
                               ~^
                               %ld
play_mod.c:303:5:
     p_module->tune_length);
     ~~~~~~~~~~~~~~~~~~~~~       
gcc -g -O2  -o arctracker arctracker.o initialise.o read_mod.o play_mod.o -lasound 
```

The rest were all complaining about a format specifier being invalid for type `long int`. According to [this thread](https://stackoverflow.com/questions/38561/what-is-the-argument-for-printf-that-formats-a-long) that could be fixed by prefixing the specifier with `l`.

[I did that](https://github.com/richardjwild/arctracker/commit/9ba0ce6de08fa03b033b4aa1b94d07ca67824d43) which left just one warning:

```
~/arctracker$ make arctracker
gcc -g -O2 -c arctracker.c
arctracker.c:22:1: warning: return type defaults to ‘int’ [-Wimplicit-int]
 main(int argc, char *argv[])
 ^~~~
gcc -g -O2 -c initialise.c
gcc -g -O2 -c read_mod.c
gcc -g -O2 -c play_mod.c
gcc -g -O2  -o arctracker arctracker.o initialise.o read_mod.o play_mod.o -lasound
```

That was warning about an implicit return type for the main function, [the fix for which](https://github.com/richardjwild/arctracker/commit/f900208b5250a9e53d1dc7716cffe82985e78915) was simple. After that, Arctracker compiled silently. Beautiful.

```
~/arctracker$ make arctracker
gcc -g -O2 -c arctracker.c
gcc -g -O2 -c initialise.c
gcc -g -O2 -c read_mod.c
gcc -g -O2 -c play_mod.c
gcc -g -O2  -o arctracker arctracker.o initialise.o read_mod.o play_mod.o -lasound
```

[[Previous: Automake and Autoconf|Automake and Autoconf]] | [[Next: Let The Refactoring Begin|Let The Refactoring Begin]]