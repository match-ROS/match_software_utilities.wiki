# Unable to contact my own server at ...
If the local machine is given a hostname (you can see it within the termial as user@hostname at the beginning of each line). If this hostname is not defined within the /etc/hosts file with the proper ip the ros bringup procedure throws a RLExcepltion since the machine cannot ping itself.
## Solution:
Specify the hosts ip within the /etc/hosts file 