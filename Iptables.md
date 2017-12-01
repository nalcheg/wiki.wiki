проброс порта в одной сети 192.168.0.73:3388 на 192.168.0.75:3306
-----------------------------------------------------------------
```
iptables -t nat -A PREROUTING -p tcp -d 192.168.0.73 --dport 3388 -j DNAT --to-destination 192.168.0.75:3306
iptables -t nat -A POSTROUTING -p tcp -d 192.168.0.75 --dport 3306 -j SNAT --to-source 192.168.0.73
```