## BGP
### Define Instance
* `router bgp AS_Number_for_Router`
### Identify Peers
* `(config-router) neighbor ip_of_peer remote-as as-number-of-peer`
### Advertise Networks within AS
* `(config-router) network network_address mask subnet_mask`
### Share OSFP
* `redistribute ospf instance_number`