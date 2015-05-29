Configure robot to wifi: `RICE240DEV`  
Download PUTTY  
+ Type in IP address: i.e. Azul `10.0.0.8`  
+ user:`pi`  
+ password:`raspberry`  

`ls`  
`cd HROS1-Framework/`  
+ `cd Linux/project/rme`  
`make`  
`./rme`  

+ `cd Linux/project/ps3_demo`  
`make`  
`sudo apt-get install bluez-utils bluez-compact bluez-hcidump libush`  
`cd sixpair`  
`./sixpair_rpi`  
'./start_rpi

+ `cd HROS1-Framework/Linux/project/walk_tuner`  
`make`  
`sudo./walk_tuner`

+ `cd HROS1-Framework/Linux/project/rme`  
`make`  
`sudo./rme`

'on' turns the robot servos on in rme
'list' shows the list of commands in rme  
'set' sets the servo position in rme
'i' creates a new column in rme
'i 1' creates a second column in rme and so forth

ls shows all the files within that folder  
cd moves to uppermost folder 
cd .. moves up two folders 
"help" menu for list of commands  

References:
https://github.com/Interbotix/HROS1-Framework/wiki/rme
https://github.com/Interbotix/HROS1-Framework/wiki/ps3_demo
https://github.com/Interbotix/HROS1-Framework/wiki/walk_tuner