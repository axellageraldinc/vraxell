# vraxell

Lightweight Linux gaming wrapper that temporarily pauses KDE Plasma desktop services (`plasmashell` and `krunner`) while a game is running to reclaim **~196 MiB** of GPU VRAM, then restores them automatically when the game exits (even on a crash).

## How It Works

KDE Plasma splits its display stack into two pieces:
- **`kwin_wayland`** — drives your monitor, refresh rate, HDR, VRR, and game window *(kept running)*.
- **`plasmashell` + `krunner`** — draws your wallpaper, taskbar, widgets, and launcher *(paused while gaming)*.

When your game exits, a built-in `EXIT`/`INT`/`TERM` trap automatically restarts the paused services so your desktop pops right back in 1–2 seconds.

## Install

```bash
install -Dm755 vraxell ~/.local/bin/vraxell
```

## Usage (Steam Launch Options)

```bash
PROTON_USE_PIPEWIRE=0 vraxell game-performance %command%
```

*(Or wrap any command directly: `vraxell <command>`)*

## Customization

Edit the `SERVICES` array at the top of `vraxell` to add or remove `systemd --user` units (for example, `hyperhdr.service` if you don't use ambient lighting while gaming).
