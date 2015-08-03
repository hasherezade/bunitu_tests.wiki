Scripts for communication with Bunitu Trojan C&amp;Cs<br/>
-

<u>Use at your own risk!</u><br/>

Files:

+ <b>cnc1_test.py</b> - registers your host as a proxy bot in the Bunitu botnet (communicate with C&C#1)
+ <b>cnc2_test.py</b> - checks if the given host is a Bunitu Tunneling C&C (communicate with C&C#2)
+ bunitucommon.py - set of common functions for scripts to communicate with bunitu C&Cs
+ util.py - set of general utility functions for scripts to communicate with bunitu C&Cs

Options:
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