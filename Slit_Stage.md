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



