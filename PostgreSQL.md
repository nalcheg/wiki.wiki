* dump database\
```PGPASSWORD=postgres pg_dump -Fc -h 127.0.0.1 -U postgres -d database > dump```
* restore database dump\
```PGPASSWORD=postgres pg_restore -Fc -h 127.0.0.1 -U postgres -d database < dump```