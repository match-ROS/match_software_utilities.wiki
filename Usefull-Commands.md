**Fehler:** find: ‘./.gvfs’: Keine Berechtigung
**Lösung:**
`umount /home/useraccount/.gvfs && rm -rf .gvfs/`
