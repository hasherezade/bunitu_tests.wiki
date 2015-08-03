Scripts for communication with Bunitu Trojan C&amp;Cs<br/>
-

<u>Use at your own risk!</u><br/>

**_Files:_**

+ <b>cnc1_test.py</b> - registers your host as a proxy bot in the Bunitu botnet (communicate with C&C#1)
+ <b>cnc2_test.py</b> - checks if the given host is a Bunitu Tunneling C&C (communicate with C&C#2)
+ bunitucommon.py - set of common functions for scripts to communicate with bunitu C&Cs
+ util.py - set of general utility functions for scripts to communicate with bunitu C&Cs

<hr></hr>
_**Constants:**_<br/><br/>
<p>
<b>util.py:</b><br/>
<pre>
REBOOT_TIME = 1434924029619    # (arbitrary chosen) fake time of last
                               # system reboot in millisec
</pre>
<b>cnc1_test.py:</b><br/>
<pre>
HOST_1 = 'ns3.joinparty4beer.xyz'        # hardcoded in the sample:
                                         # b71832a8326b598208f49bf13e5b961f

PORT_1 = 53                    # typical for Bunitu

MALWARE_VERSION = 0xf0b9       # hardcoded in the sample:
                               # b71832a8326b598208f49bf13e5b961f

XORVALUE = 0x16ec1a31          # value used in calculation of C&C IP,
                               # may be different for different version

HARD_TICKS = 0x67701bf6        # arbitrary chosen value
TIMEOUT = 1
</pre>
<b>cnc1_test.py:</b><br/>
<pre>
VERBOSE = False
TUNNEL_HOST = 'ns1.joinparty4beer.xyz    # hardcoded in the sample:
                                         # b71832a8326b598208f49bf13e5b961f

PORT_1 = 53                    # typical for Bunitu

MALWARE_VERSION = 0xf0b9       # hardcoded in the sample:
                               # b71832a8326b598208f49bf13e5b961f

XORVALUE = 0x16ec1a31          # value used in calculation of C&C IP, may be 
                               # different for different version
TIMEOUT = 3
</pre>
</p>
<hr/>
_**Options:**_
<pre>
<b>./cnc1_test.py</b> --help
usage: cnc1_test.py [-h] [--id NEW_ID] [--genid] [--once] [--ip CNC_IP]
                    [--host CNC_HOST] [--port CNC_PORT] [--xorval CNC_XORVAL]

This script can be used to register your host as a proxy in the Bunitu botnet.

optional arguments:
  -h, --help           show this help message and exit
  --id NEW_ID          Specify a new bot id to use. This must be a binary
                       string. Use the --genid command to generate one.
  --genid              Generate a new bot id string and quit.
  --once               Only send one request. The default is to repeatedly
                       send requests ever 10min to mimic the real bot.
  --ip CNC_IP          C&C (explicit) IP
  --host CNC_HOST      C&C Host (alternative for explicit IP, use internal
                       algorithm to get C&C IP),
                       default=ns3.joinparty4beer.xyz
  --port CNC_PORT      C&C port, default=53
  --xorval CNC_XORVAL  XOR value used to resolve C&C IP, default=384571953
                       (0x16ec1a31)
</pre>

<pre>
<b>./cnc2_test.py</b> --help
usage: cnc2_test.py [-h] [--id NEW_ID] [--genid] [--verbose] [--host CNC_HOST]
                    [--ip CNC_IP] [--port CNC_PORT] [--xorval CNC_XORVAL]
                    [--timeout CNC_TIMEOUT]

This script can be used to register your host as a proxy in the Bunitu botnet.

optional arguments:
  -h, --help            show this help message and exit
  --id NEW_ID           Specify a new bot id to use. This must be a binary
                        string. Use the --genid command to generate one.
  --genid               Generate a new bot id string and quit.
  --verbose             Deploy script in verbose mode.
  --host CNC_HOST       C&C Host (alternative for explicit IP, use internal
                        algorithm to get C&C IP),
                        default=ns1.joinparty4beer.xyz
  --ip CNC_IP           C&C (explicit) IP
  --port CNC_PORT       C&C port, default=53
  --xorval CNC_XORVAL   XOR value used to resolve C&C IP, default=384571953
                        (0x16ec1a31)
  --timeout CNC_TIMEOUT
                        Timeout fot C&C response, default=3

</pre>