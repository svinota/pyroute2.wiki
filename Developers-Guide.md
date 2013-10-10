# Quickstart

**pyroute2** in two words:

```
$ sudo pip install pyroute2
$ cat >example.py <<EOF
> from pyroute2 import IPRoute
> ip = IPRoute()
> print([x.get_attr('IFLA_IFNAME') for x in ip.get_links()])
> EOF
$ python example.py 
['lo', 'p6p1', 'wlan0', 'virbr0', 'virbr0-nic']
```
# Main classes

The package contains many classes, but mainly you should work with these:

## NetlinkSocket

Generic netlink socket with some reasonable defaults. Provides a way to get parsed netlink packets.
* Import link: `from pyroute2.netlink import NetlinkSocket`
* File: `./pyroute2/netlink/__init__.py`

The simplest class, that connects together the netlink parser and a generic Python `socket` implementation. Provides method `get()` to receive the next message from netlink socket and parse it. It is just simple socket-like class, it implements no buffering or like that. It spawns no additional threads, leaving this up to developers.

**Please note**, that netlink is an asynchronous protocol with non-guaranteed delivery. You should be fast enough to get all the messages in time. If the message flow rate is higher than the speed you parse them with, exceeding messages will be dropped.

Currently, there can be only one object of this class per process. Nämlich, you can create many, but only the first one will receive all the responses from the OS kernel. NetlinkSocket objects are not thread-safe.

## Netlink

Generic netlink parser, that implements core architecture.
* Import line: `from pyroute2.netlink import Netlink`
* File: `./pyroute2/netlink/__init__.py`

As with NetlinkSocket class, there can be only one Netlink object per process.

The main goal of this class is to provide an abstract netlink interface. It automatically starts several threads:

```
>>> from pyroute2.netlink import Netlink
>>> import threading
>>> nl = Netlink()
>>> [x.name for x in threading.enumerate()]
['MainThread', 'Netlink I/O', 'Masquerade cache', 'Reasm and parsing']
>>> 
```

Here the Netlink object is working in the thread it was started from (MainThread). The Netlink object is thread-safe, so you can share it between threads, if your project is multithreaded.

Netlink I/O thread (class `IOThread`) is started automatically, if you don't provide a host to connect to, or the flag `do_connect=False` (see the constructor). Reasm and parsing thread (`IOThread._feed_buffers`) implements the packet buffer, reassembling and parsing. Since messages in the netlink protocol can be dropped, so the primary goal of the I/O thread is to get and enqueue all the packets, the parsing can be done in another thread later with some lower priority — thus allowing to cope with packet bursts. The last one, masquerade cache (`IOThread._expire_masq`), is used, when two Netlink objects are connected through some IPC, be it TCP connection or local UNIX socket (more on the remote netlink see in the docs).

So, if you do not trust threads, that are spawned automatically and are controlled by some internal module logic — better use NetlinkSocket. Just keep in mind, that the packet buffering should be implemented anyway. Somehow.

## nlmsg_base

Base class of all netlink messages.
* Import line: `from pyroute2.netlink.generic import nlmsg_base`
* File: `./pyroute2/netlink/generic.py`

This class is used to represent messages as dictionaries, to encode and decode them. You can see usage samples in `./pyroute2/netlink/rtnl/` directory — there are all implemented RTNetlink messages.

## IPRoute

The object, dedicated to work with RTNetlink protocol. Inherits Netlink.
* Import line: `from pyroute2 import IPRoute`
* File: `./pyroute2/netlink/iproute.py`

Contains many shortcut functions to work with RTNetlink — get, add, delete addresses, routes, qdiscs and so on.

RTNetlink parser (class MarshalRtnl, file `./pyroute2/netlink/iproute.py`) inherits Marshal class (file `./pyroute2/netlink/__init__.py`), so inspect it carefully, if you want to change the way that the netlink messages are parsed.

# Usage

## Simplest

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

## More complex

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

## Even more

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