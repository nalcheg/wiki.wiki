```
rsync -e 'ssh -p22222' -avz --delete --bwlimit=<kb/second> --exclude=.ccache --exclude=build /src/folder/ 10.0.0.2:/dst/folder
```