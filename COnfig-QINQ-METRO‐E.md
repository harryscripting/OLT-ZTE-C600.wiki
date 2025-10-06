GPON00#sho running-config-inter gpon_onu-1/1/7:23
!<if-intf>
interface gpon_onu-1/1/7:23
$
!</if-intf>
!<xpon>
interface gpon_onu-1/1/7:23
  tcont 4 name METRO profile UP-200M
  gemport 4 name METRO tcont 4
$
pon-onu-mng gpon_onu-1/1/7:23
  service METRO gemport 4
  vlan port eth_0/1 mode transparent
$
!</xpon>
GPON00#sho running-config-interface vport-1/1/7.23:4        
!<if-intf>
interface vport-1/1/7.23:4
$
!</if-intf>
!<MSAN>
interface vport-1/1/7.23:4
  service-port 4 other-all tls-vlan 2929
  qos traffic-policy DOWN-225280KA3 direction egress
$