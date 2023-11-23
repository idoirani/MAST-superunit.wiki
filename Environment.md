# Environment Hub software requirements

This section details the requirements for the Environment hub software implementation, to ensure system is safe for operation


## Environment Api functionality

* example of interaction with Environment  API

```
from mast.environment.api import EnvApi
e = EnvApi(type = 'rain') 
while e.is_cond(freq = 0.1): #testing frequency in Hz 
     e.is_safe = True
if not e.is_cond(freq = 0.1):
     e.is_safe = False
     e.set_return_cond(t=20)

```  

the EnvApi should accept various environment types, e.g., `type = wind` , `type = clouds` , `type = humidity` , `type = temperature` , `type = time` , `type = light` etc. 

