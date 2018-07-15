-R, --routines\
-E, --events\
--single-transaction (disable --lock-all-tables)\
-x, --lock-all-tables\

- dump\
```mysqldump -ER --single-transaction wordpress > wordpress.dump.sql```
- restore\
```mysql wordpress < wordpress.dump.sql```