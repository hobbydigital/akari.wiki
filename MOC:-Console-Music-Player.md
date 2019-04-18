Apex comes with [*Music On Console*][1] preinstalled.

MOC is a console app for listening to music. It is very easy to use, and has all the features you need for bringing your record collection to your terminal.

[1]: https://en.wikipedia.org/wiki/Music_on_Console

On Apex, you can launch MOC with the `tunes` command, which is an alias for `mocp --theme akari`. You can add arguments to that command (or just use `mocp` directly).

Launching MOC starts a server that continues running in the background if you detach from it (by hitting <kbd>q</kbd>).

If you enter `tunes` while the MOC server is already running, the new player instance will attach to the existing server automatically (picking up exactly where you left off).

You can use <kbd>Q</kbd> to quit, killing the server as the player is exited.