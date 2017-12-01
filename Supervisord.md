* `service supervisor restart` перезапуск всех отслеживаемых приложений, без обновления конфигов
* `supervisorctl restart %APP_NAME%` перезапуск приложения %APP_NAME%, без обновления конфига
* `supervisorctl restart %APP_NAME%:` перезапуск всех экземпляров приложения %APP_NAME%, без обновления конфига
* `supervisorctl reread` обновление конфигов всех приложений, без перезапуска
* `supervisorctl update` перезапуск приложений для которых обновился конфиг