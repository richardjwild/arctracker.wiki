Having deleted `get_arguments` there now was only one function left in `initialise.c` so naturally my attention was drawn to it. It was called `load_file` and its job was to read the file contents into memory, which it did by repeatedly `realloc`-ing a memory buffer and `fread`-ing the file in. Some distant voice at the back of my memory called out to me, "mmap." This function can map a file directly into the memory space, which is ideal for my needs here and significantly less complicated (double win), [so I rewrote the function to use it](https://github.com/richardjwild/arctracker/commit/4428019d7564995476cabea6d159288a35ca827c). I then [moved the load_file function](https://github.com/richardjwild/arctracker/commit/60dfdb7dd75b65e089d761d3a123bd939b5ba045) into `read_mod.c` and created a struct to hold the file size and its mapped address, which enabled me to delete `initialise.c` and its header file entirely.

Now I was focussed on the code that loaded the file, I decided I didn't like that there was a data structure for the module and another data structure for the samples, and that the two were separate. The samples data structure should be integral to the module data structure, [so I integrated it in](https://github.com/richardjwild/arctracker/commit/e97e76bb4a87087c5fc0d561db5e6a0a054cabb1). There was now no need to separately pass the samples data structure around, so I [removed the associated parameters](https://github.com/richardjwild/arctracker/commit/a91c3d3475f1c52f88ee1b87efddbef9c7776845), and [then some more](https://github.com/richardjwild/arctracker/commit/40728c6870173bb089d014e3110fb18b40a63126). The global complexity was coming down nicely.

I've mentioned before how I hated the way so many of the functions returned status codes, and practically the first thing I did was create an error module that avoided the need to pass them around. The `read_file` function was returning a status code too but I really wanted it to return a `module_t` struct instead. This was a bit too big a job to accomplish in one go though, so I began by [refactoring the read_tracker_file function](https://github.com/richardjwild/arctracker/commit/c1ce7db71e80ca5c9a2cd1c7082a424c351971d4) to return a struct, and removing all the error status code checks as I went. I followed this with [a big cleanup](https://github.com/richardjwild/arctracker/commit/93c372cf3c48d056bc06fc356ae24d4811c02748) that deleted a lot of lines. I then gave [the same treatment](https://github.com/richardjwild/arctracker/commit/095a39accc97536b6b52e2ba0eca51f703b0af21) to the `read_desktop_tracker_file` function which also deleted a lot of lines, which enabled me finally to [rewrite the read_mod function](https://github.com/richardjwild/arctracker/commit/8daa756164da5345ab15cc858f4f2f82a0b498ee) so that it returned a struct as I desired. I then [removed some unused things](https://github.com/richardjwild/arctracker/commit/21a1bfcf10a57f175a190bfc410f78c2fc9e3968) from `main()`, [gave it a good polish](https://github.com/richardjwild/arctracker/commit/a8b70e4eb59b61263cf456321f57b5d6aa1060e1) and [replaced tabs with spaces](https://github.com/richardjwild/arctracker/commit/ab0f6c2e6ff9d75d7b5979dfc186ebaf59d24dc6). Just for good measure, I [made some pointer arguments const](https://github.com/richardjwild/arctracker/commit/ff478ea1db04fd7498ed0ee839f93e4a55e7fe4d) where possible to enforce immutability, bearing in mind the aphorism "when it is not necessary to change, it is necessary not to change."

Finally with all this done, my `main` function looked like this. Isn't it beautiful?

```
#include "arctracker.h"
#include "configuration.h"
#include "read_mod.h"
#include "play_mod.h"
#include "oss.h"
#include "alsa.h"

audio_api_t initialise_audio_api();

int main(int argc, char *argv[])
{
    read_configuration(argc, argv);
    module_t module = read_file();
    audio_api_t audio_api = initialise_audio_api();
    play_module(&module, audio_api);
    audio_api.finish();
    exit(EXIT_SUCCESS);
}

audio_api_t initialise_audio_api()
{
    switch (configuration().api)
    {
        case OSS:
            return initialise_oss();
        case ALSA:
            return initialise_alsa();
    }
}
```

I was not quite done yet though. It made more sense to pass the whole `mapped_file_t` struct to the [read_tracker_file and read_desktop_tracker_file](https://github.com/richardjwild/arctracker/commit/968cd778bcd70d11697d6972f8220540c6b30215) functions so I did that. There were some unused things in `read_mod.c` so [I removed them](https://github.com/richardjwild/arctracker/commit/5aba58af3f6d86df9f3baa6fd90e7c7be8aefcb6) and for good measure I [removed all the #ifdef DEVELOPING](https://github.com/richardjwild/arctracker/commit/372893cce9f31688bc66db9f9b5f6debc779094f) blocks that were cluttering up the code terribly.

One last thing, I noticed that the command options in the readme file were wrong so [I corrected them](https://github.com/richardjwild/arctracker/commit/5004a721f6d72317ed4935261400fb45c525d228).

[[Previous: Arguments|Arguments]] | [[Next: Use the Standard Libraries!|Use the Standard Libraries!]]