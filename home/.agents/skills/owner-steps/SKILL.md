---
name: owner-steps
description: Use before giving the user any terminal command, install, token, secret, config change or other setup step to run themselves, whether in chat, a doc, a release card or an issue. Checks their real setup in the dotfiles first, then writes complete copy-paste steps with every value inline, long-running commands kept alive, and secrets entered hidden.
---

# Owner steps

A step the user runs has to work the first time on their machine. Never guess their setup and never hand over a bare command.

## 1. Check the setup first

Read these before writing a step. On the user's Mac they are in `~/.dotfiles`; anywhere else, read `secretcity/dotfiles` on GitHub.

- `packages/bundle`: the Brewfile. Rely only on tools listed there, or include the `brew install` step.
- `home/.config/`: `fish/` (shell), `ghostty/` (terminal), `herdr/config.toml` (multiplexer; keys under `[keys]`).
- `home/.local/bin/`: helper scripts, including `coffee`.

When this skill was written that meant Ghostty, fish, herdr (prefix `Ctrl-;`, detach `prefix d`), `coffee` for `caffeinate`, Doppler and OrbStack, and no tmux. If the files say otherwise, the files win.

Write commands for fish: `set -gx NAME value`, not `export`; `(cmd)`, not `$(cmd)`.

## 2. Make every step complete

- Say where it runs: which machine, which folder, and a new Ghostty tab or herdr pane.
- Put every value inline: names, IDs, paths, lists of repos. Never write "see file X" or "the values in repos.yaml"; read the file and paste the values.
- Leave no placeholder such as `<account id>` that you could have looked up. If only the user knows a value, say exactly where to find it.
- Say what success looks like and what to do if it fails.

## 3. Keep long-running commands alive

Anything that runs for more than a few minutes, or has to outlive the terminal window, runs in herdr, kept awake, with a log:

1. In Ghostty, run `herdr` (it opens or reattaches the session), then open a new tab with `Ctrl-;` then `c`.
2. Run the command wrapped like this:

   ```fish
   caffeinate -i <command> 2>&1 | tee ~/Library/Logs/<name>.log
   ```

3. Detach with `Ctrl-;` then `d`. The command keeps running in the herdr server after Ghostty closes. Keep the Mac on power; closing the lid can still sleep it.
4. To check on it, run `tail -f ~/Library/Logs/<name>.log`. To reattach, run `herdr` in Ghostty and pick the workspace with `Ctrl-;` then `w`. To stop it, reattach and press `Ctrl-c`.

For a command that is already running, `coffee pid <pid>` keeps the Mac awake until it ends, and `coffee stop` ends that early.

## 4. Never put a secret in chat

Never ask for a secret in chat or put one on a command line. Have the user type it hidden and pipe it into Doppler, with the project and config filled in by you:

```fish
read -s -P 'Paste NAME: ' v
printf '%s' $v | doppler secrets set NAME --project <project> --config <config> --silent
set -e v
doppler secrets get NAME --project <project> --config <config> --plain | wc -c
```

The last line prints the value's length, not the value, so the user can confirm it landed.

## 5. Hand them over in one message

- Bundle every step the owner has to take into one message, in the order to run them, never one at a time.
- Where a repository still tracks owner steps in Linear, add the `Needs you` label without removing the issue's other labels, then open the `Needs you` view and check the issue shows there.
