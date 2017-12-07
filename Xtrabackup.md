* [install](https://www.percona.com/doc/percona-xtrabackup/LATEST/installation/apt_repo.html)
* [full backup/restore](https://www.percona.com/doc/percona-xtrabackup/LATEST/backup_scenarios/full_backup.html)

Создание и подготовка бэкапа
----------------------------
* `xtrabackup --user=user --password=password --backup --target-dir=/var/backups/xtrabackup`
* `xtrabackup --user=user --password=password --prepare --target-dir=/var/backups/xtrabackup`

Порядок восстановления с бэкапа
-------------------------------
* На всех нодах очищается /var/lib/mysql/*
* На первой восстанавливается бэкап
* `xtrabackup --copy-back --target-dir=/root/xtrabackup_backupfiles/`
* `chown -R mysql:mysql /var/lib/mysql`
* `galera_new_cluster`
* Затем стартует вторая нода и после синка, запускается арбитр.