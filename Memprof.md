https://github.com/arnaud-lb/php-memory-profiler
```bash
apt install php-pear php5-dev libcurl3-openssl-dev libjudy-dev libjudydebian1
echo "extension=memprof.so" >> /etc/php5/fpm/php.ini
pecl channel-update pecl.php.net && pecl install memprof-1.0.0 # for php5, for php7 - 2.0.0
```