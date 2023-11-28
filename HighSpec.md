# HighSpec software requirements

This section details the requirements for the HighSpec spectrograph software implementation.

## Hardware connections
detector: 
* USB 3.0 connection to computer 
* power supplier connected to socket 
Grating stage:
* fill out


## Camera Api functionality

* example of interaction with DeepSpec camera API

``` 
from mast.HighSpec.api import CamApi
c = CamApi(id = 1) #id = 1
st = c.get_status()
print(st) #print details on temperature of detector, whether the device is ready for exposure etc. 
```

### c.cool_down()
cool detector 
``` 
from mast.HighSpec.api import CamApi
c = CamApi(id = 1)  
c.cool_down(T = -80)
``` 

### c.warm_up()
warm up detector
``` 
from mast.HighSpec.api import CamApi
c = CamApi(id = 1)  
c.warm_up()
``` 

### c.expose()
expose camera for a certain amount of time, return readout result

``` 
from mast.HighSpec.api import CamApi
c = CamApi(id = 1)  
obs = c.expose(t = 500)
hdu = obs.to_fits()
hdu.header #containing info about exposure in this band
hdu.save(path) #this exposure can be saved individually if needed 
``` 

### c.set_binning
set binning to desired 

``` 
from mast.HighSpec.api import CamApi
c = CamApi(id = 1)  
c.set_binning([2,2])
``` 
### c.set_readout_speed()
set readout speed to 50 kHz|250 kHz|1 MHz|3 MHz
``` 
set_readout_speed = c.set_readout_speed('50 kHz')
if not set_readout_speed:
     raise Exception('Setting readout speed failed')
``` 
### c.set_readout_mode()
toggle electron multiplying capabilities of the EMCCD detector, to be chosen by user in observing plan.  
``` 
set_readout_mode = c.set_readout_mode ('EM')
if not set_readout_mode :
     raise Exception('Setting readout mode failed')
if set_readout_mode :
     print('Succesfully set readout mode to electron multiplying')
``` 



## GratApi functionality

* example of interaction with HighSpec Grating API

``` 
from mast.HighSpec.api import GratAPI
g = GratAPI() 
st = g.get_status()
print(st) #print details on grating stage position, power etc.
```
### g.set_pos
go to preset position position for various gratings
``` 
from mast.HighSpec.api import GratApi
g = GratApi()  
g.set_pos('Halpha') 
``` 

## Power
### power.is_on
Gets a power socket's state.

``` 
from mast.api.power import Socket_spec, PowerApi_spec
from mast.api import ApiException

power_switch = PowerApi_spec(id = 1)
try:
  onoff = power_switch.is_on(Socket_spec.Cover)
except ApiException as e:
  reportError(e)

``` 

### power.turn_on
Turns ON a power socket
``` 
from mast.api.power import Socket_spec, PowerApi_spec
from mast.api import ApiException

power_switch = PowerApi_spec(id = 1)
if not power_switch.is_on(Socket_spec.Cover):
  try:
    power_switch.turn_on(Socket_spec.Cover)
  except ApiException as e:
    reportError(e)
``` 

### power.turn_off
Turns OFF a power socket
``` 
from mast.api.power import Socket_spec, PowerApi_spec
from mast.api import ApiException

power_switch = PowerApi_spec(id = 1)
if not power_switch.is_on(Socket_spec.Cover):
  try:
    power_switch.turn_on(Socket_spec.Cover)
  except ApiException as e:
    reportError(e)
``` 


## HighSpec Api functionality

* example of interaction with HighSpeccamera API


### get_status()
get status of HighSpec
``` 
from mast.HighSpec.api import HSApi
hs = HSApi() 
st= hs.get_status()
print(st) #print details on DeepSpec status, e.g., status of the detector, switch etc. 
``` 


### initialize()
initialize HighSpec, i.e., bring slit to position, warm up cameras
``` 
from mast.HighSpec.api import HSApi
hs = HSApi() 
hs.initialize() # bring slit to position, warm up cameras
``` 


### expose()
expose on target
``` 
from mast.HighSpec.api import HSApi
hs = HSApi()
st = hs.status()
if not st.ready:
    hs.initialize()
obs_hs = hs.expose() 
hdul = obs_hs.to_fits()
hdul.header #containing info about exposure in this band
hdul.save(path) #this exposure can be saved as a FITS file with 1 extension
``` 



