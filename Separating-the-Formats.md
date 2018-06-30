Previously I had been doing a lot of work in `read_mod.c` and during that I had decided the next thing I wanted to do was to move all the code related to reading a Tracker module into one compilation unit and all that related to reading a Desktop Tracker module into another. This job began simply enough, I created a new file `tracker_module.c` with associated header and [copied all the code into it](https://github.com/richardjwild/arctracker/commit/c0b605e97cd479164a90649b11c4fc4f6d71072e) that dealt with Tracker modfiles. As ever, I then [renamed the parameters](https://github.com/richardjwild/arctracker/commit/b393f723f5837b0a6ca977cfb7318d3d6f4fe651) because I heartily disliked this practice of prefixing all the parameter names with `p_`.

Next a created another file `desktop_tracker_module.c` and header file, and [copied all the code related to Desktop Tracker modules](https://github.com/richardjwild/arctracker/commit/572fd8f21d3b2971bc19b090f8d5d33c3d752a06) into that. That turned out to be a single monolithic function, so I resolved to do something about that later.

While doing this I hatched the idea that it would be cool to [use runtime polymorphism](https://github.com/richardjwild/arctracker/commit/53c34725fa457767f32ed63a41f2b6d294825f25) to encapsulate the module formats behind a common interface, just as I had previously done with the different audio APIs. So I created an interface:

```
typedef struct {
    bool (*is_this_format)(mapped_file_t);
    module_t (*read_module)(mapped_file_t);
} module_format;
```

[[Previous: Reading the File|Reading the File]]