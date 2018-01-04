Замена в файле:<br/>
<pre>sed -i 's/listen = \/var\/run\/php5-fpm.sock/listen = 9000/g' /etc/php5/fpm/pool.d/www.conf</pre>

sed -e 's/# "\\e\[5\~": history-search-backward/"\\e\[5\~": history-search-backward/g' /etc/inputrc
sed -e 's/# "\\e\[6\~": history-search-forward/"\\e\[6\~": history-search-forward/g' /etc/inputrc