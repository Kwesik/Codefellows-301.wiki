# CIDR Notation

CIDR notation is the act of subnetting a method of assigning Internet Protocols  (IP) addresses that improves the efficiency of address distribution which then replaces the older system based on Class A, B, and C networks.   

An IP address can be parsed into its network identifier and host identifier by applying a network mask to the address -- another dot address, with ones wherever a bit is used to indicate the network portion of the address. For example, a classic Class B would be written as 255.255.0.0.

CIDR reduced the problem of wasted IPv4 address space without causing an explosion in the number of entries in a routing table. CIDR also lets one routing table entry for a subnet represent an aggregation of networks  about which only a router closer to the destination actually needs to know the details.