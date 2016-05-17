```python
##
# experimental code
#
# the «parser2» branch
from pyroute2.iproute import IPBatch
from pyroute2.iproute import IPRoute

ipr = IPRoute()  # ordinary IPRoute object
b = IPBatch()    # batch object with the same API as IPRoute

# create a «test» dummy interface
ipr.link("add", ifname="test", kind="dummy")
idx = ipr.link_lookup(ifname="test")[0]

for i in range(2, 255):
    # add IPv4 address to the batch request
    b.addr("add", index=idx, address="10.0.0.%i" % i, mask=24)

# send all compiled packets at once as one data chunk
ipr.sendto(b.batch, (0, 0))
b.reset()  # reset the batch buffer
ipr.close()
```