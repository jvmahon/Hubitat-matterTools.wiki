# 1. Methods
This library implements Matter Cluster Spec Section 1.5, On/Off cluster command. This expands on Hubitat's built-in methods to allow control by endpoint and using named parameters. 

The library includes the methods listed below and further described in the matterTools [Wiki](https://github.com/jvmahon/Hubitat-matterTools/wiki)

`````
void off(ep: ep:getEndpointIdInt(device)) 
`````

`````
void on(ep: getEndpointIdInt(device))
`````

`````
void toggleOnOff( ep: getEndpointIdInt(device)) 

`````

`````
void offWithEffect( ep: getEndpointIdInt(device), effectIdentifier: 0, effectVariant:0) 

`````

`````
void onWithTimedOff( ep: getEndpointIdInt(device), onTime10ths: 10, offWaitTime10ths:0 ) 

`````
2. Location of Library
https://github.com/jvmahon/Hubitat-matterTools