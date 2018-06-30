Previously I had been doing a lot of work in `read_mod.c` and during that I had decided the next thing I wanted to do was to move all the code related to reading a Tracker module into one compilation unit and all that related to reading a Desktop Tracker module into another. This job began simply enough, I created a new file `tracker_module.c` with associated header and [copied all the code into it](https://github.com/richardjwild/arctracker/commit/c0b605e97cd479164a90649b11c4fc4f6d71072e) that dealt with Tracker modfiles. As ever, I then [renamed the parameters](https://github.com/richardjwild/arctracker/commit/b393f723f5837b0a6ca977cfb7318d3d6f4fe651) because I heartily disliked this practice of prefixing all the parameter names with `p_`.

Next a created another file `desktop_tracker_module.c` and header file, and [copied all the code related to Desktop Tracker modules](https://github.com/richardjwild/arctracker/commit/572fd8f21d3b2971bc19b090f8d5d33c3d752a06) into that. That turned out to be a single monolithic function, so I resolved to do something about that later.

While doing this I hatched the idea that it would be cool to [use runtime polymorphism](https://github.com/richardjwild/arctracker/commit/53c34725fa457767f32ed63a41f2b6d294825f25) to encapsulate the module formats behind a common interface, just as I had previously done with the different audio APIs. So I created an interface:

```
typedef struct {
    bool (*is_this_format)(mapped_file_t);
    module_t (*read_module)(mapped_file_t);
} module_format;
```

The idea is quite simple. I intended to pass an array of all the supported formats to the `read_mod` function, and it would loop through them all and call `is_this_format` for each in turn on the mapped modfile until one of them returns `true`. The one that says "yes!" would then have its `read_module` function called to return the `module_t` struct. In this way, `read_mod.c` became completely agnostic of the modfile format: it no longer had any dependency on either `tracker_module.h` or `desktop_tracker_module.h`. Instead, the main function in `arctracker.c` assembled all the supported formats:

```
int main(int argc, char *argv[])
{
    read_configuration(argc, argv);
    module_format formats[] = {tracker_format(), desktop_tracker_format()};
    module_t module = read_file(formats, 2);
    audio_api_t audio_api = initialise_audio_api();
    play_module(&module, audio_api);
    audio_api.finish();
    exit(EXIT_SUCCESS);
}
```

This meant that the `read_file` function now looked like this, which I thought was particularly clean:

```
module_t read_file(module_format *formats, int no_formats)
{
    mapped_file_t file = load_file(configuration().mod_filename);

    for (int i = 0; i < no_formats; i++)
    {
        module_format format = formats[i];
        if (format.is_this_format(file))
        {
            module_t module = format.read_module(file);
            printf("File is %s format.\n", module.format_name);
            printf("Module name: %s\nAuthor: %s\n", module.name, module.author);
            return module;
        }
    }

    error("File type not recognised");
}
```

As was the case when I applied the same treatment to the audio APIs, I was surprised to discover that once the code compiled, it worked first time. Implementing runtime polymorphism in C is easier than I would have guessed.

[[Previous: Use the Standard Libraries!|Use the Standard Libraries!]]