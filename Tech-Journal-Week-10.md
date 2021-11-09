### Create Standard AC
```
1. Create ACL:
device(config)# ip access-list standard Net1
device(config-std-nacl-Net1)# deny host 10.157.22.26 
device(config-std-nacl-Net1)# deny 10.16.4.0 0.0.0.255
device(config-std-nacl-Net1)# permit any 
2. Apply to interface
device(config)# int eth 1/1 
device(config-if-e10000-1/1)# ip access-group Net1 in
```
### Create Extended AC
```
1. Create Access List
(config)# ip access-list extended MYACL
(config-nacl-myacl)# deny tcp host 10.0.0.2 host 10.0.1.2 eq 80 
(config-nacl-myacl)# deny tcp 10.0.0.0 0.0.0.255 10.0.1.0 0.0.0.255 eq 23 
(config-nacl-myacl)# permit ip any any
2. Apply to Interface
(config)# interface fastEthernet 0/0 
(config-if)# ip access-group MYACL in
```
### Notes
* When you delete an AC make sure you delete it from the Interface as well. 