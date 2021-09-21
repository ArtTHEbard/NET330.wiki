### DHCP with ServerPool
* On the Services tab of the server, toggle DHCP to on. 
* Enter in the information required per VLAN, and hit add. 
### DHCP Relay
* `config t, interface vlan x`
* `ip helper-address DHCP SERVER ADDRESS`