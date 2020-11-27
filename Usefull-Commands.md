# **Fehler:** find: ‘./.gvfs’: Keine Berechtigung 
**Lösung:**
`umount /home/rosmatch/.gvfs && rm -rf .gvfs/`
