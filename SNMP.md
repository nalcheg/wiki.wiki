# Minimal working config
with extended commands
```
agentAddress  udp:0.0.0.0:161
rocommunity   zpublic default
sysLocation   Sitting on the Dock of the Bay
extend-sh     111     date
extend-sh     112     date
```
command for get extended OIDs
```
root@debian:~# snmpwalk -On -v 2c -c zpublic 127.0.0.1 .1.3.6.1.4.1.8072.1.3.2.4.1.2
.1.3.6.1.4.1.8072.1.3.2.4.1.2.3.49.49.49.1 = STRING: Sat Dec  9 20:09:50 +07 2017
.1.3.6.1.4.1.8072.1.3.2.4.1.2.3.49.49.50.1 = STRING: Sat Dec  9 20:09:50 +07 2017
```
# Questions, links
[Why does snmp fail to use its own MIBs?](https://serverfault.com/questions/440285/why-does-snmp-fail-to-use-its-own-mibs) **SOLUTION**: `sudo apt install snmp-mibs-downloader`
