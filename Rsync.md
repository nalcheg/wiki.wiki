```
rsync -e 'ssh -p22222' -avz --delete --append-verify --bwlimit=<kb/second> --exclude=.ccache --exclude=build /src/folder/ 10.0.0.2:/dst/folder
```
options
---
`-e 'ssh -p22222'` - environments, ssh port for example\
`--delete` - delete\
`--bwlimit=<KiB/second>` - bandwith limit, in 1024 bytes by default \
`--stats` - \
`--append-verify`