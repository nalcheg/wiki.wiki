# Vk API auth
https://vk.com/dev/auth_mobile
* create app, for example `standalone`, enable `Open API` for app, set `Authorized redirect URI` to `https://oauth.vk.com/blank.html`  
* https://oauth.vk.com/authorize?client_id=%APPLICATION_ID%&scope=%PERMISSIONS%&redirect_uri=https://oauth.vk.com/blank.html&response_type=token&v=5.95
* get `access_token` from redirected url
