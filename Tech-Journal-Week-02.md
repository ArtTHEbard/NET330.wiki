## Cisco Switch Configuration
### CLI
* Enter privileged mode: `enable`
* Enter configuration mode: `config`
### VLANS
* configure port range: `(config)interface range FastEthernet 0/x-y`
* assign port range vlan: `(config-if-range)switchport access vlan x`
### Trunk Ports
* CLI: switch port to trunk: `switchport mode trunk`
* In the Core Switch Config Tab, provide the VLAN Number and Name, and hit "Add".
* Under the Interfaces Tab, change the port type to "Trunk", and ensure the VLANS are selected.
* Do the same for the Edge Switches. 
* Only connect trunk ports to trunk ports. 
### Routing
* `(config)ip routing` 
* `(config)interface vlan 100 `
* `(config-if)ip address 10.25.100.1 255.255.255.0 `
* `no shutdown 
