# Slit stage software requirements

This section details the requirements for the slit stage component software implementation.

## Hardware connections
* fill in 



## Slit Stage Api Functionality

* example of interaction with slit stage API

``` 
from mast.Slit.api import SlitAPI
sl = SlitAPI() 
st = sl .get_status()
print(st) #print details on availability, position
```

### sl.get_pos()
get current position


### sl.set_pos()
set current position
``` 
from mast.Slit.api import SlitAPI
sl = SlitAPI() 
st = sl.get_status()
if st.available: 
    sl.set_pos('DeepSpec')
```

A custom position can also be set: 
``` 
sl.set_pos(x = 50) #x is position along slit in fractional distance
```



## Power
### power.is_on
Gets a power socket's state.

``` 
from mast.api.power import Socket_spec, PowerApi_spec
from mast.api import ApiException

power_switch = PowerApi_spec(id = ##)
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

power_switch = PowerApi_spec(id = ##1)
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

power_switch = PowerApi_spec(id = ##)
if not power_switch.is_on(Socket_spec.Cover):
  try:
    power_switch.turn_on(Socket_spec.Cover)
  except ApiException as e:
    reportError(e)
``` 




