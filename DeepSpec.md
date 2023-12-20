# DeepSpec software requirements

This section details the requirements for the DeepSpec spectrograph software implementation.

## Hardware connections
* Ethernet connection to computer 
* power supplier connected to socket 



## Camera Api functionality

* example of interaction with DeepSpec camera API

``` 
from mast.DeepSpec.api import CamApi
c = CamApi(id = 1) #id between 1 and 4 
st = c.get_status()
print(st) #print details on temperature of detector, whether the device is ready for exposure etc. 
```

### c.cool_down()
cool detector 
``` 
from mast.DeepSpec.api import CamApi
c = CamApi(id = 1)  
c.cool_down(T = -70)
T_det = c.get_T_detector()
T_back = c.get_T_back()
``` 
### c.is_safe()
``` 
from mast.DeepSpec.api import CamApi
c = CamApi(id = 1)  
c.cool_down(T = -70)
T_det = c.get_T_detector()
T_back = c.get_T_back()
``` 

### c.warm_up()
warm up detector
``` 
from mast.DeepSpec.api import CamApi
c = CamApi(id = 1)  
c.warm_up()
``` 

### c.expose()
expose camera for a certain amount of time, return readout result

``` 
from mast.DeepSpec.api import CamApi
c = CamApi(id = 1)  
obs = c.expose(t = 500)
hdu = obs.to_fits()
hdu.header #containing info about exposure in this band
hdu.save(path) #this exposure can be saved individually if needed 
``` 

### c.set_binning
set binning to desired 

``` 
from mast.DeepSpec.api import CamApi
c = CamApi(id = 1)  
c.set_binning([2,2])
``` 
### c.set_readout_mode
set readout speed to 50 kHz|250 kHz|1 MHz|3 MHz

``` 
from mast.DeepSpec.api import CamApi
c = CamApi(id = 1)  
c.set_readout_mode('50 kHz') 50 kHz|250 kHz|1 MHz|3 MHz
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


## DeepSpec Api functionality

* example of interaction with DeepSpec camera API


### get_status()
get status of DeepSpec
``` 
from mast.DeepSpec.api import DSApi
ds = DSApi() 
st= ds.get_status()
print(st) #print details on DeepSpec status, e.g., status of 4 detectors, switch etc. 
``` 


### initialize()
initialize DeepSpec, i.e., bring slit to position, warm up cameras
``` 
from mast.DeepSpec.api import DSApi
ds = DSApi() 
ds.initialize() # bring slit to position, warm up cameras
``` 


### expose()
expose on target
``` 
from mast.DeepSpec.api import DSApi
ds = DSApi()
st = ds.status()
if not st.ready:
    ds.initialize()
obs_ds = ds.expose() 
hdul = obs_ds.to_fits()
hdul.header #containing info about exposure in this band
hdul.save(path) #this exposure can be saved as a FITS file with 4 extensions, one for each band
``` 



