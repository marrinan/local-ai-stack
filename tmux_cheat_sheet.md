# Tmux Survival Guide

**The Golden Rule:** The Prefix is `Ctrl + b` (then release both). Almost all commands require the Prefix first.

## 1. Managing Panes (Requires Prefix)
* `%` : Split vertically (left/right)
* `"` : Split horizontally (top/bottom)
* `Arrow Keys` : Move cursor between active panes
* `x` : Close the current pane (confirms with 'y')
* `z` : Toggle zoom on current pane (full-screen)

## 2. Scrolling & Selecting (Requires Prefix)
* `[` : Enter Copy Mode (scroll up/down with arrows/trackpad)
* `q` or `Esc` : Exit Copy Mode 

## 3. Session Management (NO Prefix - type in prompt)
* `tmux new -s [name]` : Create new named session
* `tmux attach -t [name]` : Reattach to background session
* `tmux ls` : List active sessions

## 4. The Escape Hatch (Requires Prefix)
* `d` : Detach from Tmux (leaves processes running in background)

## 5. Resurrect & Continuum (Requires Prefix)
*(Continuum automatically saves every 15 minutes)*
* `Ctrl-s` : Manually save state
* `Ctrl-r` : Manually restore state
