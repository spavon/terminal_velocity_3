# Terminal Velocity 3

Terminal Velocity 3 is a TUI application for managing-plain text notes.
It combines finding and creating notes in a single minimal interface and
delegates the note-taking itself to your `$EDITOR`.

![Terminal Velocity 3 Screencast](./tv3.gif)

The interface concept is taken from [Notational
Velocity](http://notational.net/).

This is an active fork of
[terminal-velocity-notes/terminal_velocity](https://github.com/terminal-velocity-notes/terminal_velocity)
and a port from Legacy Python to **Python 3**.

## Installation

### User site installation

This installs to `~/.local/`.  It doesn't need root privileges and keeps
your system-wide Python installation clean.  If you want to install
system-wide just drop the `--user` flag and prepend the last line with
`sudo -H`.

```bash
git clone https://github.com/spavon/terminal_velocity_3.git
cd terminal_velocity_3
pip3 install --user .
```
