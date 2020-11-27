### Jede 100te Nachricht echo'n
rostopic echo /virtual_master/mastepose --filter "(m.header.seq % 100)  == 0"
