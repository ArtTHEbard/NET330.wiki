## OSPF
### Enable OSPF
* Create instance: router ospf _number_ 
* State what networks to advertise: `network network_address wildcard_network_mask area 0`
  * [Wildcard table](https://en.wikipedia.org/wiki/Wildcard_mask)
* Enable Authentication
```
Router#configure terminal
Enter configuration commands, one per line.  End with CNTL/Z.
Router(config)#interface fa0/0
Router(config-if)#ip ospf message-digest-key 1 md5 cisco@123
Router(config-if)#exit
Router(config)#router ospf 100
Router(config-router)#area 2 authentication message-digest
Router(config-router)#exit
```
* Check Authentication Status
  * Router# sh ip ospf int INTERFACE
  * Look for authentication enabled and key is set. 

https://community.cisco.com/t5/networking-documents/ospf-authentication/ta-p/3131640