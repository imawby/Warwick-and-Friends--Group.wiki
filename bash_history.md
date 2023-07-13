## Enhanced bash history search
You can quickly search through your command history by typing a character or two from the command you want to run and then using the arrow keys to navigate through your history of the relevant command, without having to skip by unrelated commands. The following change to your `~/.inputrc` file adds this ability
```
"\e[A": history-search-backward
"\e[B": history-search-forward
"\e[OA": history-search-backward
"\e[OB": history-search-forward
```
Just note that once you start cycling through commands, if you decide you just want to get back to a blank command line without executing anything, you'll need to hit `Ctrl-C`.

While at the bash prompt the 'reverse i-search' tool can be invoked by hitting `Ctrl-R`. As you type a partial command in, your command history is fuzzy-search and the most recent match is displayed, continue pressing `Ctrl-R` to cycle through all matches. When a match is displayed press `Enter` to run the command. The 'reverse-i-search' mode can be exited using `Esc` or `Ctrl-C`.
