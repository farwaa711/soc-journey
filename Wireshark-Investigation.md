Network Threat Investigation — Final Report
Investigation status
Preliminary

Observed activity: Repeated TCP SYN packets
Field	Finding
Source IP	192.168.105.1
Destination IP	203.0.113.50
Destination port	443
Protocol	TCP
SYN packets	15
SYN-ACK responses	0
RST responses	0
Timing	Closely spaced
Source port	Same across observed packets


Assessment

The capture contains 15 closely spaced SYN packets directed to the same destination IP and port. No corresponding SYN-ACK or RST packets were observed.

This is consistent with repeated connection attempts or TCP SYN retransmissions. The available evidence does not establish malicious intent or a successful connection.

Additional limitation: 203.0.113.50 belongs to a reserved documentation IP range, so it should not be treated as a real public attack destination.
