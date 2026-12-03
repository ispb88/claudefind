# claudefind

Find a past [Claude Code](https://claude.com/claude-code) chat by what was said in it, and resume it.

```
claudefind                                   # asks what to search for (Enter alone = start a new chat)
claudefind nginx redirect loop               # pick from the matches (resumes directly if only one)
claudefind -l nginx redirect                 # just list the top matches
claudefind -n 2 nginx redirect               # resume the 2nd match
claudefind -k 20 printer                     # show up to 20 matches
```

- Searches your own and Claude's words in each chat transcript (not tool output).
- Every keyword must appear; common filler words are ignored and simple plurals/-ing/-ed are folded.
- Ranked by how often the keywords appear, with your own messages counting triple.
- Skips the chat you're running it from, if any.

## Which chats

Like `claude --resume`, claudefind looks at the chats started in the folder you run it from,
and resumes (or starts) the chat there. To always use one folder no matter where you are,
set `CLAUDEFIND_DIR`:

```
export CLAUDEFIND_DIR=~/notes
```

## Install

Needs Python 3 and the `claude` CLI on your PATH. No other dependencies.

```
curl -o ~/.local/bin/claudefind https://raw.githubusercontent.com/ispb88/claudefind/main/claudefind
chmod +x ~/.local/bin/claudefind
```

Handy on a hotkey, e.g. Hyprland:

```
bind = SUPER, N, exec, kitty --directory ~/notes claudefind
```

## License

MIT
