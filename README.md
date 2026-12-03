# claudefind

Find a past [Claude Code](https://claude.com/claude-code) chat by what was said in it, and resume it.

```
claudefind                                   # asks what to search for (Enter alone = start a new chat)
claudefind missive todoist relay             # pick from the matches (resumes directly if only one)
claudefind -l missive relay                  # just list the top matches
claudefind -n 2 missive relay                # resume the 2nd match
claudefind -k 20 printer                     # show up to 20 matches
```

- Searches your own and Claude's words in each chat transcript (not tool output).
- Every keyword must appear; common filler words are ignored and simple plurals/-ing/-ed are folded.
- Ranked by how often the keywords appear, with your own messages counting triple.
- Skips the chat you're running it from, if any.

## Home folder

`claude --resume` only lists chats started in the current folder, so claudefind works on one
"home" folder: it searches the chats started there and resumes (or starts) chats in it.
The default is `~/.ops`; set `CLAUDEFIND_DIR` to use another:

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
bind = SUPER, N, exec, kitty claudefind
```

## License

MIT
