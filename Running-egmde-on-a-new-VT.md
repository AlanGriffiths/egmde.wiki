This incantation is surprisingly hard to get right:
```bash
sudo openvt -sw -- env -i su -l $USER -c egmde
```

_Note: This also only works when run from a graphical desktop (e.g. Unity or GNOME): It fails from a VT or via `ssh` as "Seat has no active session"._