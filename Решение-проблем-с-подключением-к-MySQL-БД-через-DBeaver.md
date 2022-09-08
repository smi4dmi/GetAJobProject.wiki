База данных приложения NewBook для тестирования создавалась в MySQL Workbench (и сервер был запущен на нем).

При попытке подключения к ней через клиент DBeaver (с целью ознакомления с инструментом) возникала ошибка:

**"Public Key Retrieval is not allowed"**

Необходимо разрешить клиенту автоматически запрашивать Public Key с сервера. Решается достаточно просто.

В DBeaver, в "Connection settings", на вкладке "Driver properties" изменить значение параметра "allowPublicKeyRetrieval" на TRUE и перезапустить соединение.

![DBConnectivity](https://user-images.githubusercontent.com/99080245/189120201-5d9e86ab-37d4-4744-bfc4-fbf6f95b9349.png)



