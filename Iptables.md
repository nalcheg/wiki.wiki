https://medium.com/swlh/https-medium-com-iximiuz-laymans-iptables-101-9277f9072afb

Проброс порта в одной сети 
--------------------------
например 192.168.0.73:3388 на 192.168.0.75:3306
```
sudo iptables -t nat -A PREROUTING -p tcp -d 192.168.0.73 --dport 3388 -j DNAT --to-destination 192.168.0.75:3306
sudo iptables -t nat -A POSTROUTING -p tcp -d 192.168.0.75 --dport 3306 -j SNAT --to-source 192.168.0.73
```

Forward all traffic from host to TOR
------------------------------------
```
sudo iptables -t nat -I PREROUTING -s 10.0.0.28 -p tcp --syn -j REDIRECT --to-ports 9040
```
