# Simple

Threadless RT netlink monitoring with blocking I/O calls:

```
>>> from pyroute2.netlink.iproute import IPRSocket
>>> from pprint import pprint
>>> s = IPRSocket()
>>> s.bind()
>>> pprint(s.get())
[{'attrs': [('RTA_TABLE', 254),
            ('RTA_DST', '2a00:1450:4009:808::1002'),
            ('RTA_GATEWAY', 'fe80:52:0:2282::1fe'),
            ('RTA_OIF', 2),
            ('RTA_PRIORITY', 0),
            ('RTA_CACHEINFO',
             {'rta_clntref': 0,
              'rta_error': 0,
              'rta_expires': 0,
              'rta_id': 0,
              'rta_lastuse': 5926,
              'rta_ts': 0,
              'rta_tsage': 0,
              'rta_used': 1})],
  'dst_len': 128,
  'event': 'RTM_DELROUTE',
  'family': 10,
  'flags': 512,
  'header': {'error': None,
             'flags': 0,
             'length': 128,
             'pid': 0,
             'sequence_number': 0,
             'type': 25},
  'proto': 9,
  'scope': 0,
  'src_len': 0,
  'table': 254,
  'tos': 0,
  'type': 1}]
>>> 

```

# More complex

IPRoute objects allows not only simple monitoring or querying of RT netlink, but also clusterization of IPRoute instances. Simple local sample:

```
>>> from pyroute2 import IPRoute
>>> from pprint import pprint
>>> ip = IPRoute()
>>> ip.monitor()
>>> pprint(ip.get())
[{'attrs': [('RTA_TABLE', 255),
            ('RTA_DST', 'ff02::1:2'),
            ('RTA_OIF', 3),
            ('RTA_PRIORITY', 0),
            ('RTA_CACHEINFO',
             {'rta_clntref': 1,
              'rta_error': 0,
              'rta_expires': 0,
              'rta_id': 0,
              'rta_lastuse': 0,
              'rta_ts': 0,
              'rta_tsage': 0,
              'rta_used': 0})],
  'dst_len': 128,
  'event': 'RTM_NEWROUTE',
  'family': 10,
  'flags': 512,
  'header': {'error': None,
             'flags': 0,
             'host': 'netlink://16',
             'length': 108,
             'pid': 0,
             'sequence_number': 0,
             'type': 24},
  'proto': 0,
  'scope': 0,
  'src_len': 0,
  'table': 255,
  'tos': 0,
  'type': 1}]
>>> 
```

IPRoute objects have many methods to get the information about Linux network objects:

```
>>> pprint(ip.get_routes()[0])
{'attrs': [('RTA_TABLE', 254),
           ('RTA_GATEWAY', '10.34.131.254'),
           ('RTA_OIF', 2)],
 'dst_len': 0,
 'event': 'RTM_NEWROUTE',
 'family': 2,
 'flags': 0,
 'proto': 4,
 'scope': 0,
 'src_len': 0,
 'table': 254,
 'tos': 0,
 'type': 1}
>>> pprint(ip.get_neighbors()[0])
{'attrs': [('NDA_DST', 'ff02::2'),
           ('NDA_LLADDR', '33:33:00:00:00:02'),
           ('NDA_PROBES', 0),
           ('NDA_CACHEINFO',
            {'ndm_confirmed': 309550224,
             'ndm_refcnt': 0,
             'ndm_updated': 309544224,
             'ndm_used': 309544224})],
 'event': 'RTM_NEWNEIGH',
 'family': 10,
 'flags': 0,
 'ifindex': 33554432,
 'ndm_type': 64,
 'state': 0}
>>>
```

But IPRoute objects start additional threads to implement transparent authentication, message reassembling and so on. Sometimes it can become an overkill for simple projects, in these cases consider usage of IPRSocket.

Starting and usage of remote IPRoute objects is described in the project documentation, with all the pros and contras: http://peet.spb.ru/pyroute2/remote.html

# Even more

The library has also IPDB module. It is a database synchronized with the kernel, containing some of the information. It can be used also to set up IP settings in a transactional manner:

```
>>> from pyroute2 import IPDB
>>> from pprint import pprint
>>> ip = IPDB()
>>> pprint(ip.by_name.keys())
['bond0',
 'lo',
 'vnet0',
 'em1',
 'wlan0',
 'macvtap0',
 'dummy0',
 'virbr0-nic',
 'virbr0']
>>> ip.lo
{'promiscuity': 0,
 'operstate': 'UNKNOWN',
 'qdisc': 'noqueue',
 'group': 0,
 'family': 0,
 'index': 1,
 'linkmode': 0,
 '__align': 0,
 'ipaddr': [('127.0.0.1', 8), ('::1', 128)],
 'mtu': 65536,
 'broadcast': '00:00:00:00:00:00',
 'num_rx_queues': 1,
 'txqlen': 0,
 'ifi_type': 772,
 'address': '00:00:00:00:00:00',
 'flags': 65609,
 'ifname': 'lo',
 'num_tx_queues': 1,
 'ports': [],
 'change': 0}
>>> 
```

More info about IPDB look in the docs: http://peet.spb.ru/pyroute2/modules.html#ipdb