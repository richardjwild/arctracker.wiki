Obviously a necessary first step was to get Arctracker running again. I found [its page on SourceForge](https://sourceforge.net/projects/arctracker/?source=directory), downloaded the latest 0.2.0 release and unpacked the tarball. I ran the `configure` script straight away, because of course I did:

```
$ ./configure
checking for a BSD-compatible install... /usr/local/bin/ginstall -c
checking for gcc... gcc
checking for C compiler default output file name... a.out
checking whether the C compiler works... yes
checking whether we are cross compiling... no
checking for suffix of executables...
checking for suffix of object files... o
checking whether we are using the GNU C compiler... yes
checking whether gcc accepts -g... yes
checking for gcc option to accept ANSI C... none needed
checking for snd_pcm_writei in -lasound... no
checking for artsc-config... no
checking for ARTSC - any version... no
*** The $ac_path_lib_artsc_config script installed by ARTSC could not be found.
*** If ARTSC was installed in PREFIX, make sure PREFIX/bin is in
*** your path, or set the ARTSC_CONFIG environment variable to the
*** full path to $ac_path_lib_artsc_config.
checking for arts_write in -lartsc... no
checking how to run the C preprocessor... gcc -E
checking for egrep... grep -E
checking for ANSI C header files... rm: conftest.dSYM: is a directory
rm: conftest.dSYM: is a directory
yes
checking for sys/types.h... yes
checking for sys/stat.h... yes
checking for stdlib.h... yes
checking for string.h... yes
checking for memory.h... yes
checking for strings.h... yes
checking for inttypes.h... yes
checking for stdint.h... yes
checking for unistd.h... yes
checking for stdlib.h... (cached) yes
checking for string.h... (cached) yes
checking sys/ioctl.h usability... yes
checking sys/ioctl.h presence... yes
checking for sys/ioctl.h... yes
checking sys/soundcard.h usability... no
checking sys/soundcard.h presence... no
checking for sys/soundcard.h... no
configure: error: Header file sys/soundcard.h not found!
```

That wasn't really very surprising, I developed the app on Linux and I didn’t hold out much hope that my Macbook would support [OSS](http://www.opensound.com/oss.html). At least the configure script was doing its job properly!

## Getting It To Build

I really wanted to do this on my main machine, which these days is a Macbook, but a quick look at the CoreAudio documentation showed that the SDK is available in C++ and Objective-C, while Arctracker is written in plain old C. I'm sure it could be easily made to work, but I wanted to begin with baby steps. I decided a Mac port would have to wait. First of all I wanted it to run and make sound without modification. I needed a Linux machine to work on. Initially I experimented with Vagrant but I could not get audio to work that way - people who use tools like Vagrant probably aren't bothered about whether audio works - so eventually I downloaded an Ubuntu 17.01 iso and installed it on a fresh VirtualBox instance: finally sound came out of the thing.

Therefore I unpacked the tarball and typed `./configure` again. This time, success. Before I could compile it I had to install `gcc` and `make`; having done so, compilation produced some warnings but it did compile:

```
~/arctracker$ make
gcc -g -O2  -c arctracker.c
gcc -g -O2  -c initialise.c
gcc -g -O2  -c read_mod.c
read_mod.c: In function 'validate_modfile':
read_mod.c:843:3: warning: format '%d' expects argument of type 'int', but argument 3 has type 'long int' [-Wformat=]
   fprintf(stderr,"Modfile corrupt - number of voices %d invalid\n", p_module->num_channels);
   ^
read_mod.c:858:3: warning: format '%d' expects argument of type 'int', but argument 3 has type 'long int' [-Wformat=]
   fprintf(stderr,"Modfile corrupt - tune length %d invalid\n", p_module->tune_length);
   ^
read_mod.c:863:3: warning: format '%d' expects argument of type 'int', but argument 3 has type 'long int' [-Wformat=]
   fprintf(stderr,"Modfile corrupt - number of patterns %d invalid\n", p_module->num_patterns);
   ^
read_mod.c:880:6: warning: format '%d' expects argument of type 'int', but argument 4 has type 'long int' [-Wformat=]
      fprintf(stderr,"Modfile corrupt - sample %d volume %d invalid\n", i, p_sample->volume);
      ^
read_mod.c:885:6: warning: format '%d' expects argument of type 'int', but argument 4 has type 'long int' [-Wformat=]
      fprintf(stderr,"Modfile corrupt - sample %d length %d invalid\n", i, p_sample->sample_length);
      ^
read_mod.c:892:7: warning: format '%d' expects argument of type 'int', but argument 4 has type 'long int' [-Wformat=]
       i, p_sample->repeat_offset, p_sample->sample_length);
       ^
read_mod.c:892:7: warning: format '%d' expects argument of type 'int', but argument 5 has type 'long int' [-Wformat=]
gcc -g -O2  -c play_mod.c
play_mod.c: In function 'initialise_values':
play_mod.c:262:3: warning: format '%d' expects argument of type 'int', but argument 2 has type 'long int' [-Wformat=]
   printf("Playing position 1 of %d", p_module->tune_length);
   ^
play_mod.c: In function 'update_counters':
play_mod.c:303:5: warning: format '%d' expects argument of type 'int', but argument 4 has type 'long int' [-Wformat=]
     p_module->tune_length);
     ^
gcc -g -O2    -o arctracker arctracker.o initialise.o read_mod.o play_mod.o
```

With `sudo make install` the program was installed:

```
~/arctracker$ which arctracker
/usr/local/bin/arctracker
```

Now I want to know whether it works or not. Fortunately I also uploaded a few example modfiles to SourceForge, so I downloaded and extracted them, and tried it out:

```
~/example_modfiles$ arctracker cream.trk
File is TRACKER format.
Module name: cream of the earth
Author: Converted From Amiga
/dev/dsp: No such file or directory
```

Clearly things have changed since the last time I touched this program. Even then OSS was obsolete, having been supplanted by [ALSA](https://www.alsa-project.org/main/index.php/Main_Page). I had built ALSA support into Arctracker, so I tried that option instead:

```
~/example_modfiles$ arctracker --alsa cream.trk
ALSA sound output not available
```

That was unexpected, so I went back and looked at the output from `./configure` again:

```
checking for snd_pcm_writei in -lasound... no
```

Damn and blast, they must have changed the C api for ALSA. In my desperation I resorted to googling "what happened to /dev/dsp" and found [this thread](https://www.linuxquestions.org/questions/linux-general-1/what-happened-to-dev-dsp-in-ubuntu-10-10-a-862717/) asking that very question. The answer (that I had forgotten) was to run arctracker in OSS-compatibility mode. This meant installing the `alsa-oss` package, and then finally success:

```
~/example_modfiles$ aoss arctracker cream.trk
```

Romeo Knight's [Cream Of The Earth](https://www.youtube.com/watch?v=RVPngm2FcpY) wafted out of my speakers.

## Figuring Out What is What

Now that I could run it and it worked, I needed to import it into a git repository. That meant identifying what needs to be tracked and what is generated:

```
-rw-r--r-- 1 richard richard  23843 May 26  2005 aclocal.m4
-rwxr-xr-x 1 richard richard 118128 Mar 30 12:54 arctracker
-rw-r--r-- 1 richard richard   4500 May 26  2005 arctracker.c
-rw-r--r-- 1 richard richard  12407 May 26  2005 arctracker.h
-rw-r--r-- 1 richard richard  14680 Mar 30 12:54 arctracker.o
-rw-r--r-- 1 richard richard   2526 Mar 30 12:54 config.h
-rw-r--r-- 1 richard richard   2386 May 26  2005 config.h.in
-rw-r--r-- 1 richard richard  19048 Mar 30 13:42 config.log
-rwxr-xr-x 1 richard richard  28764 Mar 30 13:42 config.status
-rwxr-xr-x 1 richard richard 188290 May 26  2005 configure
-rw-r--r-- 1 richard richard   1264 May 26  2005 configure.in
-rw-r--r-- 1 richard richard  18009 May 26  2005 COPYING
-rw-r--r-- 1 richard richard  11988 May 26  2005 initialise.c
-rw-r--r-- 1 richard richard  27480 Mar 30 12:54 initialise.o
-rw-r--r-- 1 richard richard   1047 May 26  2005 INSTALL
-rwxr-xr-x 1 richard richard   9505 May 26  2005 install-sh
-rw-r--r-- 1 richard richard   2668 May 26  2005 log_lin_tab.h
-rw-r--r-- 1 richard richard   1500 Mar 30 13:42 Makefile
-rw-r--r-- 1 richard richard   1532 May 26  2005 Makefile.in
-rw-r--r-- 1 richard richard  38057 May 26  2005 play_mod.c
-rw-r--r-- 1 richard richard  73864 Mar 30 12:54 play_mod.o
-rw-r--r-- 1 richard richard   2391 May 26  2005 README
-rw-r--r-- 1 richard richard  24447 May 26  2005 read_mod.c
-rw-r--r-- 1 richard richard  59640 Mar 30 12:54 read_mod.o
```

Obviously `arctracker` and `*.o` are all generated so they went straight into `.gitignore`. The `configure` script is definitely generated too. I didn’t recognise the `install-sh` script either, so I added both of these to `.gitignore`. What about `Makefile`? I was pretty sure that was generated, but a bit of experimenting soon showed that things had changed a fair bit since I last used autoconf/automake, so I decided to add the scripts I had to git since they were working. I would worry about how to bring my `configure.in` and `Makefile.in` scripts up to date later.

One final thing, although I originally developed Arctracker using `vi` and the command line, I’ve grown too used to using an IDE in the mean time, so I decided I was going to use one for this. I'm not familiar with the tools C programmers tend to use nowadays, so I searched for recommendations and quickly found Code::Blocks. I actually remembered that one from my C programming days, though I never used it back in the day, so I decided I'd give it a try. I imported my project, which was fairly painless, and added the `.cbp` configuration file to my `.gitignore`, and I was all set.

[[Previous: Tracker and Desktop Tracker|Tracker and Desktop Tracker]] | [[Next: Making a Start|Making a Start]]