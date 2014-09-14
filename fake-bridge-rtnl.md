```
from pyroute2 import IPRoute

ip = IPRoute()
msg = {'ifname': 'virbr0', 
       'commands': {'attrs': [['IFBR_STP', 1],
                              ['IFBR_SETFD', 4],
                              ['IFBR_SETMAXAGE', 10]]}}
try:
    ip.setbr(**msg)
except:
    import traceback
    traceback.print_exc()
ip.release()
```