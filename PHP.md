[[Composer]]
---

Run PHP builtin webserver with XDebug
---
Combo example: php web server and xdebug from cli. \
```shell
php -dxdebug.remote_enable=1 -dxdebug.remote_port=9000 -dxdebug.remote_host=10.0.0.1 -S 0.0.0.0:8000 -t /var/www/lumen/public/
```

[[Memprof]]
---

Accessing ang changing privates via Closure::bind
---
https://habr.com/en/post/450554/

Test private/protected methods
------------------------------
```php
public function testDateConverter()
{
    $convertedDate = $this->invokeMethod($this->object, 'dateConverter', ['13.05.2017']);
    $this->assertEquals('2017-05-13', $convertedDate);
}

/**
 * Call protected/private method of a class.
 *
 * @param object &$object    Instantiated object that we will run method on
 * @param string $methodName Method name to call
 * @param array  $parameters Array of parameters to pass into method
 *
 * @return mixed Method return
 * @throws \ReflectionException
 */
public function invokeMethod(&$object, $methodName, array $parameters = array())
{
    $reflection = new \ReflectionClass(\get_class($object));
    $method = $reflection->getMethod($methodName);
    $method->setAccessible(true);

    return $method->invokeArgs($object, $parameters);
}
```
Test private/protected property and constant
---
```php
<?php
$a = new A();
$reflection = new \ReflectionClass($a);
$property = $reflection->getProperty('privateProperty');
$property->setAccessible(true);
$property->setValue($a, 'new-value');
echo $a->getPrivateProperty();
echo $reflection->getConstant('CLASS_PRIVATE_CONSTANT');
```
