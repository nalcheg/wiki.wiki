Install
=======
* add repo ```deb http://downloads.linux.hpe.com/SDR/repo/mcp/ubuntu xenial/current non-free```
* add keys
```
curl http://downloads.linux.hpe.com/SDR/hpPublicKey1024.pub | apt-key add -
curl http://downloads.linux.hpe.com/SDR/hpPublicKey2048.pub | apt-key add -
curl http://downloads.linux.hpe.com/SDR/hpPublicKey2048_key1.pub | apt-key add -
curl http://downloads.linux.hpe.com/SDR/hpePublicKey2048_key1.pub | apt-key add -
```

Usage
=====

```
hpacucli ctrl all show config [detail]
hpacucli ctrl all show status
hpacucli ctrl slot=0 pd all show [detail]
hpacucli ctrl slot=0 pd all show status
hpacucli ctrl slot=0 ld all show [detail]
hpacucli ctrl slot=0 ld all show status
```
