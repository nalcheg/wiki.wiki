Send POST request
```
curl -d "param1=value1&param2=value2" -X POST http://localhost:3000/data
```
Send composer.lock to https://security.sensiolabs.org/check_lock for security check
```
curl -H "Accept: text/plain" https://security.sensiolabs.org/check_lock -F lock=@composer.lock
```