https://www.kami-no.ru/?p=39

https://mariadb.com/kb/en/mariadb-enterprise/mariadb-maxscale-21-readwrite-splitting-with-galera-cluster/

**`/etc/maxscale.cnf`**
```
[maxscale]
threads=16

[Splitter Service]
type=service
router=readwritesplit
servers=dbserver1, dbserver2, dbserver3
enable_root_user=1
user=maxscaleUser
passwd=maxscaleUserPassword

[Splitter Listener]
type=listener
service=Splitter Service
protocol=MySQLClient
port=3306

[dbserver1]
type=server
address=10.0.0.1
port=3306
protocol=MySQLBackend

[dbserver2]
type=server
address=10.0.0.2
port=3306
protocol=MySQLBackend

[dbserver3]
type=server
address=10.0.0.3
port=3306
protocol=MySQLBackend

[Galera Monitor]
type=monitor
module=galeramon
disable_master_failback=1
servers=dbserver1, dbserver2, dbserver3
user=maxscaleUser
passwd=maxscaleUserPassword

[CLI]
type=service
router=cli

[CLI Listener]
type=listener
service=CLI
protocol=maxscaled
socket=default
```