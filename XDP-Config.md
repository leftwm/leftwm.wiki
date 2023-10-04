As of XDP 0.18.0, desktop environments and window managers are expected to have their own `portals.conf`—https://github.com/flatpak/xdg-desktop-portal/issues/1077#issuecomment-1688007044

You can put your XDP config at `~/.config/xdg-desktop-portal` with a filename `leftwm-portals.conf` or something similar:

```ini
[preferred]
# use xdg-desktop-portal-gtk for every portal interface
default=gtk
```

That is if you want everything be done by `xdg-desktop-portal-gtk`. You can choose other portals but *some do not support every portal interface*.