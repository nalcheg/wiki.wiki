Замена в файле:
<pre>sed -i 's/listen = \/var\/run\/php5-fpm.sock/listen = 9000/g' /etc/php5/fpm/pool.d/www.conf</pre>
Раскомментирование history-search-backward, history-search-forward в /etc/inputrc в Debian:
<pre>sed -e 's/# "\\e\[5\~": history-search-backward/"\\e\[5\~": history-search-backward/g' /etc/inputrc
sed -e 's/# "\\e\[6\~": history-search-forward/"\\e\[6\~": history-search-forward/g' /etc/inputrc</pre>