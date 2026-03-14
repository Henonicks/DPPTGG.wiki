This library was made as a helping tool for my C++ Discord bot that uses [D++](https://github.com/brainboxdotcc/DPP). That's why that library is a dependency of this one. If your bot is written in C++, chances are, you are using D++ and you don't have to worry about installing anything, but if not, it's really lightweight anyway.

All this library does is use D++'s classes to send/receive HTTP requests to/from [top.gg](https://docs.top.gg/docs). The supported features currently include:
- Listen/request to votes for whatever **project** you're backing.
- Post/get your **bot**'s specs (only the server count is supported both by the API and the library) or slash commands.
- Request a list of bots like the one you get when you visit [top.gg's home page](https://top.gg).
- Check whether a specific user has voted for your **bot** in the last 12 hours or not. (Deprecated, the feature of the next bullet point is more advanced).
- See when was the last time a specific user has voted for your **project**.
- Get info on your own **project**.

DPPTGG supports C++17, the lowest version of C++ that's supported by D++. If, on your system, D++ is compilable, so is DPPTGG. Currently it doesn't use coroutines so you will need to use callbacks instead.

Now let's check out, in detail, what we can do.