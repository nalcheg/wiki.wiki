Установка:
---
```apt install ipsec-tools strongswan-starter```

Для автоматического запуска:
---
``systemctl enable strongswan``<br/>
``systemctl enable ipsec``

Управление:
---
``ipsec restart``<br/>
``ipsec status``<br/>
``ipsec statusall``

Конфиги:
---
**/etc/ipsec.conf**
```
config setup

conn %%connection name%%
    authby=secret
    auto=route
    keyexchange=ike
    left=%%host ip address%%
    right=%%remote ip address%%
    type=transport
    compress=no
```

**/etc/ipsec.secrets**
```
%%host ip address%% %%remote ip address%% : PSK "%%secret key%%"
```

**/etc/network/interfaces config**
```
auto tun0
iface tun0 inet static
   address 10.6.13.0
   netmask 255.255.255.254
   pointopoint 10.6.13.1
   pre-up iptunnel add tun0 mode gre local %%host ip address%% remote %%remote ip address%% ttl 255
   post-up ip r a 10.0.0.0/24 via 10.6.13.1
   post-down iptunnel del tun0
```

