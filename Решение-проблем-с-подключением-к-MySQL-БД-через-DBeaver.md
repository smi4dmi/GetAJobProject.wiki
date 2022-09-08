База данных приложения NewBook для тестирования создавалась в MySQL Workbench.

При попытке подключения к ней через DBeaver (с целью ознакомления с инструментом) возникала ошибка:

**"Public Key Retrieval is not allowed"**

Необходимо разрешить клиенту автоматически запрашивать Public Key с сервера. Решается достаточно просто.

В DBeaver, в "Connection settings", на вкладке "Driver properties" изменить значение параметра "allowPublicKeyRetrieval" на TRUE и перезапустить соединение.

![DBConnectivity](https://user-images.githubusercontent.com/99080245/189120018-d3ba7769-7d52-48e2-ad94-ad8dac2e78e3.png)


