База данных приложения NewBook для тестирования создавалась в MySQL Workbench (и сервер был запущен на нем).

1. При попытке подключения к ней через клиент DBeaver (с целью ознакомления с инструментом) возникала ошибка:

**`Public Key Retrieval is not allowed`**

Необходимо разрешить клиенту автоматически запрашивать Public Key с сервера. Решается достаточно просто.

В DBeaver, в "Connection settings", на вкладке "Driver properties" необходимо изменить значение параметра "allowPublicKeyRetrieval" на TRUE и перезапустить соединение.

![DBConnectivity](https://user-images.githubusercontent.com/99080245/189120201-5d9e86ab-37d4-4744-bfc4-fbf6f95b9349.png)

2. Другая ошибка, которая  может возникнуть и не позволит подключиться к серверу MySQL связана с аутентификацией пользователя root на сервере localhost.

**`Access denied for user 'root'@'localhost' (using password: YES)`**

Возникает она из-за типа аутентификации, отличного от `mysql_native_password`.
Проверить используемый тип можно через запрос:

`SELECT user, authentication_string, plugin, host FROM mysql.user;`

В поле "plugin" будет указан используемый тип.
Для разрешения соединения указанному пользователю с указанным паролем я использовал запрос на обновление:

`ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY 'Your-Root-Password';`

`FLUSH PRIVILEGES;`

После исправления ошибок, подключение через DBeaver происходит без проблем.


