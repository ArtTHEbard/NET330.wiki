### Setting a Static Route
```
R1(config)#ip route 30.0.0.0 255.0.0.0 20.0.0.1
```
### Setting NAT interfaces
```
R1(config)#interface fastEthernet 0/0
R1(config-if)#ip nat inside
R1(config-if)#exit
R1(config)#interface serial 0/0/0
R1(config-if)#ip nat outside
R1(config-if)#exit
```
### Setting NAT Rule
```
R1(config)#ip nat inside source static 10.0.0.2 50.0.0.1
```
### Configuring PAT
```
R1(config)#ip nat pool test 30.0.0.120 30.0.0.120 netmask 255.0.0.0
R1(config)#access-list 1 permit 192.168.0.0 0.0.0.255
R1(config)#ip nat inside source list 1 pool test overload
```