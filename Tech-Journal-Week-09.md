## Cisco VPN Setup
### Configure Access Lists
```
champ-router(config)# access-list number permit ip src_net  src_mask_wildcard  dst_net  dst_mask_wildcard
```
### Configure IKE ISAKMP Policy
```
R1(config)# crypto isakmp policy 10
R1(config-isakmp)# encryption aes 256
R1(config-isakmp)# authentication pre-share
R1(config-isakmp)# group 5
R1(config-isakmp)# exit
R1(config)# crypto isakmp key NET330 address public_ip_of_middlebury_router
```
### Configure IKE IPsec policy
```
R1(config)# crypto ipsec transform-set VPN-SET esp-aes esp-sha-hmac
```
### Configure VPN MAP
```
R1(config)# crypto map VPN-MAP 10 ipsec-isakmp
R1(config-crypto-map)# description VPN connection to Middlebury
R1(config-crypto-map)# set peer pub_ip_middlebury_router
R1(config-crypto-map)# set transform-set VPN-SET
R1(config-crypto-map)# match address number_of_access-list_set_above
R1(config-crypto-map)# exit
```
### Configure Crypto Map to interface
```
R1(config)# interface FastEthernet 0/0
R1(config-if)# crypto map VPN-MAP
```