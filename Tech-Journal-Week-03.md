### DHCP with ServerPool
* On the Services tab of the server, toggle DHCP to on. 
* Enter in the information required per VLAN, and hit add. 
### DHCP Relay
* Configure this step on the network ROUTER. 
* `config t, interface vlan x`
* `ip helper-address DHCP SERVER ADDRESS`
* NOTE: VLAN 1 is turned off by default. Use `no shutdown` to turn it on and keep it on. 