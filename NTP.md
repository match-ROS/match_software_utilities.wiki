# What's up with time?
## Time synchronization due ntp servers
Since the timing is a important thing while using ros or any other distributed automation concept such things like time synchonization servers exit. One is a ntp base time sinchronizing server. For our purpose the rosmaster is the ntp server for each device in the ros network. Therfore any device is getting its time by the rosmaster and therfore the dezentral clocks are synchronized.

## How to setop
While the ntp package can be easily istalled by apt, the configuration is litte more unintuitive. First you have to open the /etc/ntp.conf file and specifiy the service you want to sync against. An example file is given within this repo. For makeing this changes comming into scope you have to use the following commands:<br>
Make sure the service is stopped for the initialization
```
sudo service ntp stop
```
Get the time from the time server specified within the config file
```
sudo ntpd -gq 
```
Enables the service again for staying synchronized to the server
```  
sudo service ntp start
```
