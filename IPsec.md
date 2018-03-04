Установка:
---
```apt install ipsec-tools strongswan-starter```

Для автоматического запуска:
---
```systemctl enable strongswan```<br/>
```systemctl enable ipsec```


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