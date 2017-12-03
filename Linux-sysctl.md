[Сказ о sysctl’ях (народная пингвинская история)](https://habrahabr.ru/company/otus/blog/340870/)

[Тюним память и сетевой стек в Linux: история перевода высоконагруженных серверов на свежий дистрибутив](https://habrahabr.ru/company/odnoklassniki/blog/266005/)

#Производительность
===================
* `vm.swappiness=1` # при каком % свободной оперативной памяти будет задействован своп, 0 - своп выключен
* `vm.vfs_cache_pressure=50` # [почему ставить 50?](https://rudd-o.com/linux-and-free-software/tales-from-responsivenessland-why-linux-feels-slow-and-how-to-fix-that) | [This percentage value controls the tendency of the kernel to reclaim the memory which is used for caching of directory and inode objects.](https://www.kernel.org/doc/Documentation/sysctl/vm.txt)

#Сеть
=====
* `net.ipv4.ip_forward=1` # включение форвардинга пакетов
* `net.ipv6.conf.all.disable_ipv6 = 1` # выключение ipv6
* `net.ipv6.conf.default.disable_ipv6 = 1` # выключение ipv6
* `net.ipv6.conf.lo.disable_ipv6 = 1` # выключение ipv6
* `net.core.netdev_max_backlog=10000` # длина очереди для входящих пакетов


