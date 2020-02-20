Install
=======
<pre>php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
php -r "if (hash_file('SHA384', 'composer-setup.php') === '544e09ee996cdf60ece3804abc52599c22b1f40f4323403c44d44fdfdd586475ca9813a858088ffbc1f233e9b180f061') { echo 'Installer verified'; } else { echo 'Installer corrupt'; unlink('composer-setup.php'); } echo PHP_EOL;"
sudo php composer-setup.php --install-dir=/usr/local/bin --filename=composer
sudo chmod +x /usr/local/bin/composer
rm ./composer-setup.php</pre>


`composer update --ignore-platform-reqs`<br/>
`composer require "alcaeus/mongo-php-adapter:^1.0"`

PHP linters:
---
`composer require --dev friendsofphp/php-cs-fixer` (has more GitHub stars)\
`composer require --dev phpstan/phpstan` (has more GitHub stars)\
`composer require --dev squizlabs/php_codesniffer`\
`composer require --dev vimeo/psalm`

Running PHP-CS-Fixer via Composer:
----------------------------------
```
    "scripts": {
        "cs-check": "php-cs-fixer -v fix --config=.php_cs --dry-run --diff",
        "cs-fix": "php-cs-fixer -v fix --config=.php_cs --diff"
    },
```


[Bash completion для Composer](https://habr.com/ru/post/176715/)\
[Composer parallel install plugin](https://github.com/hirak/prestissimo)
