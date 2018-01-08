[Сказ о sysctl’ях (народная пингвинская история)](https://habrahabr.ru/company/otus/blog/340870/)

[Тюним память и сетевой стек в Linux: история перевода высоконагруженных серверов на свежий дистрибутив](https://habrahabr.ru/company/odnoklassniki/blog/266005/)

#Производительность
===================
* `vm.swappiness=1` # при каком % свободной оперативной памяти будет задействован своп, 0 - своп выключен
* `vm.vfs_cache_pressure=50` # [почему ставить 50?](https://rudd-o.com/linux-and-free-software/tales-from-responsivenessland-why-linux-feels-slow-and-how-to-fix-that) | [This percentage value controls the tendency of the kernel to reclaim the memory which is used for caching of directory and inode objects.](https://www.kernel.org/doc/Documentation/sysctl/vm.txt)
* `vm.max_map_count=262144`

#Сеть
=====
* `net.ipv4.ip_forward = 1` # включение форвардинга пакетов
* `net.ipv6.conf.all.disable_ipv6 = 1` # выключение ipv6
* `net.ipv6.conf.default.disable_ipv6 = 1` # выключение ipv6
* `net.ipv6.conf.lo.disable_ipv6 = 1` # выключение ipv6

#network perfomance tuning
-------------------------
* `net.core.netdev_max_backlog = 10000` # длина очереди для входящих пакетов
* `net.core.somaxconn = 262144` # количество возможных подключений к сокету

#увеличение буферов памяти под сетевые соединения
* `net.core.wmem_max = 33554432`
* `net.core.rmem_max = 33554432`
* `net.core.rmem_default = 8388608`
* `net.core.wmem_default = 4194394`
* `net.ipv4.tcp_rmem = 4096 8388608 16777216`
* `net.ipv4.tcp_wmem = 4096 4194394 16777216`

#остальное
* `net.ipv4.tcp_syncookies = 1`
* `net.ipv4.tcp_max_syn_backlog = 262144`
* `net.ipv4.tcp_max_tw_buckets = 720000`
* `net.ipv4.tcp_tw_recycle = 1`
* `net.ipv4.tcp_timestamps = 1`
* `net.ipv4.tcp_tw_reuse = 1`
* `net.ipv4.tcp_fin_timeout = 30`
* `net.ipv4.tcp_keepalive_time = 1800`
* `net.ipv4.tcp_keepalive_probes = 7`
* `net.ipv4.tcp_keepalive_intvl = 30`


