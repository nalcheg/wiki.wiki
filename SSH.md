## port forwarding
use `-fN` for background connection
### from remote to local
```bash
ssh -L local_port:host_on_remote_host:remote_port remote_host
```
example:
```bash
ssh -L 5432:127.0.0.1:5432 172.17.0.1
```
### from local to remote
```bash
ssh -R [bind_address:]port:host:hostport remote_host
```
example:
```bash
ssh -R 13128:127.0.0.1:3128 172.17.0.1
```

https://habr.com/post/331348/