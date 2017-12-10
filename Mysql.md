[[Xtrabackup]]
==============
[[Maxscale]]
==============

Create db and user with grants
------------------------------
```sql
CREATE DATABASE `homestead` CHARACTER SET utf8 COLLATE utf8_general_ci;
CREATE DATABASE `homestead` CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;
GRANT ALL PRIVILEGES ON `homestead`.* TO 'homestead'@'localhost' IDENTIFIED BY 'secret';
GRANT ALL PRIVILEGES ON *.* TO 'secondRoot'@'192.168.0.0/24' IDENTIFIED BY 'secret' WITH GRANT OPTION;
FLUSH PRIVILEGES;
```