## Config Registry.

Neccessary config strings for Gitlab with Registry behind reverse proxy:
```
external_url "http://gitlab.domain.example/"
nginx['redirect_http_to_https'] = true

registry_external_url 'http://registry.domain.example'
registry_nginx['redirect_http_to_https'] = true

registry['registry_http_addr'] = "0.0.0.0:5000"
```

Reverse proxy, Nginx for example, will terminate SSl for both: Gitlab and his Registry.