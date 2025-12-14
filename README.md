# tmux-gem-sessionizer

A terminal-based Ruby gem source code explorer. Search for gems on RubyGems.org, select one with fuzzy finding, and instantly open the source code in a dedicated tmux session.

Inspired by ThePrimeagen's https://github.com/ThePrimeagen/tmux-sessionizer script.

### Dependencies

- `bash`
- `curl`
- `jq`
- `fzf`
- `git`
- `tmux`

### Usage

```
tmux-gem-sessionizer
```

- Enter a **gem name** when prompted
- Select from results with `fzf`
- Browse the source in a new `tmux` session
