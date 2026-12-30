# sc-stats

An overly fancy look at what [sccache](https://github.com/mozilla/sccache) has
been up to: hit rate, compile time saved, which crates benefit and which ones
still cost you, drawn in 24-bit colour in the terminal.

![sc-stats showing 48 hours of builds](screenshot.png)

## Usage

    sc-stats              the report, for the last 12 hours
    sc-stats --anim       animated intro, then the report
    sc-stats --watch      keep animating and refresh from the log (q to quit)
    sc-stats --hours 48   a longer window
    sc-stats --plain      the same numbers as text tables (default when piped)

See `sc-stats --help` for the rest.

## Requirements

- Linux with systemd, and Python 3.9 or newer. No Python packages needed.
- A terminal with 24-bit colour, at least 80 columns wide.
- sccache running as a systemd user service that logs each lookup, see below.

## Setup

Put the script on your `PATH`:

    ln -s "$PWD/sc-stats" ~/.local/bin/sc-stats

sc-stats reads the journal of the `sccache` user unit (`--unit` picks another
one). A unit that logs what it needs, as `~/.config/systemd/user/sccache.service`:

```ini
[Unit]
Description=sccache compile cache server

[Service]
Environment=SCCACHE_START_SERVER=1 SCCACHE_NO_DAEMON=1 SCCACHE_IDLE_TIMEOUT=0
# One line per cache lookup and compile. The part after "/" is a regex that
# keeps full compiler command lines out of the journal.
Environment="SCCACHE_LOG=sccache::compiler::compiler=debug/]: (Cache |Compiled in )"
Environment=SCCACHE_LOG_MILLIS=1
ExecStart=%h/.cargo/bin/sccache
Restart=always
RestartSec=5
# Compilers run inside this unit: one running out of memory must not stop it.
OOMPolicy=continue

[Install]
WantedBy=default.target
```

Then stop any server that is already running and start the service:

    sccache --stop-server
    systemctl --user daemon-reload
    systemctl --user enable --now sccache

## Notes

- *Time saved* is an estimate: for each hit, the median time the same crate took
  to compile during the last 7 days (or the chosen window, if longer). It adds
  up compiler time, not wall-clock time.
- The *Disk* section is filled in from the journal of a `cargo-target-gc` user
  unit, a separate script that is not part of this repo. Without it, the section
  just says there were no runs.
