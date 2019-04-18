Apex comes with [*Music On Console*][1] preinstalled.

MOC is a console app for listening to music. It is very easy to use, and has all the features you need for bringing your record collection to your terminal.

[1]: https://packages.debian.org/stretch/moc

![A MOC screenshot.](https://www.cleeus.de/w/media/postdata/moc-screenshot.png)

On Apex, you can open MOC with the `tunes` command (an alias for `mocp --theme akari`).

Opening MOC starts a server that will continue running in the background if you detach from it.

Hitting <kbd>q</kbd> detaches from the server and closes the player, while <kbd>Q</kbd> quits MOC, killing the server as the player is exited.

If you enter `tunes` while the MOC server is already running, the new player will attach to the existing server automatically (picking up exactly where you left off).