[[Memprof]]
---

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
 * @param object &$object Instantiated object that we will run method on.
 * @param string $methodName Method name to call
 * @param array $parameters Array of parameters to pass into method.
 *
 * @return mixed Method return.
 */
public function invokeMethod(&$object, $methodName, array $parameters = array())
{
    $reflection = new \ReflectionClass(get_class($object));
    $method = $reflection->getMethod($methodName);
    $method->setAccessible(true);

    return $method->invokeArgs($object, $parameters);
}
```