## Config Registry.
Reverse proxy, Nginx for example, will terminate SSl for both: Gitlab and his Registry.

Neccessary config strings for Gitlab with Registry behind reverse proxy:
```
external_url "http://gitlab.domain.example/"
nginx['redirect_http_to_https'] = true

registry_external_url 'http://registry.domain.example'
registry_nginx['redirect_http_to_https'] = true

registry['registry_http_addr'] = "0.0.0.0:5000"
```
After `gitlab-ctl reconfigure` docker exec into Gitlab container and edit `/var/opt/gitlab/registry/config.yml` change in this file auth->token->real url to https, and after that restart nginx and registry. 
```
docker exec -ti gitlab bash
#vi /var/opt/gitlab/registry/config.yml
sed -i 's/http:\//https:\//g' /var/opt/gitlab/registry/config.yml
gitlab-ctl restart registry
gitlab-ctl restart nginx
```

## Register runners
```bash
gitlab-runner register -n --url %URL_TO_GITLAB% --registration-token %TOKEN% --executor shell --description "My Runner"`
```

https://gitlab.com/help/user/project/clusters/index.md#adding-an-existing-kubernetes-cluster
