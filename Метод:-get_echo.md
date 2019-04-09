### get_echo (внутренняя команда - getEcho, функция Masstransit API - нет)
```get_echo(text, query_id=None, blocking=True, timeout=0, callback=None):```

Тестовая функция, помещает команду ```getEcho``` в очередь YandexTransportProxy, и возвращает переданную строку (text) при выполнении. Остальные функции построены по такому же принципу (особено в той части которая касается асинхронного режима).

Параметры:
* **text** - текст (string), который необходимо вернуть
* **query_id** - см. общие параметры для всех функций.
* **blocking** - см. общие параметры для всех функций.
* **timeout** - см. общие параметры для всех функций.
* **callback** - см. общие параметры для всех функций.

Пример использования, синхронный режим:

```
from yandex_transport_webdriver_api import YandexTransportProxy

# Прокси-сервер находится на 172.17.0.1:25555
proxy = YandexTransportProxy('172.17.0.1', 25555)
result = proxy.get_echo("Hello!")
print(result)
```

Результат: \
```Hello!```

Пример использования, асинхронный режим:

```
import time
from yandex_transport_webdriver_api import YandexTransportProxy

def callback_fun(data):
    print('Received', data)

# Прокси-сервер находится на 172.17.0.1:25555
proxy = YandexTransportProxy('172.17.0.1', 25555)
result = proxy.get_echo("Hello!", query_id='ID001', blocking=False, callback=callback_fun)
print("Async function terminated!")
# Пусть основной поток немного подождет. 
time.sleep(20)

```

Результат:
```
Async function terminated!
Received {'id': 'ID001', 'response': 'OK', 'queue_position': 0}
Received {'id': 'ID001', 'method': 'getEcho', 'error': 0, 'message': 'OK', 'expect_more_data': False, 'data': 'Hello!'}
```

При асинхронном режиме данные приходят в виде JSON, параметр data - словарь (dictionary), содержащий в себе весь результат: \
Первый ответ приходит сразу при успешном добавлении запроса в очередь на прокси-сервере. \
```{'id': 'ID001', 'response': 'OK', 'queue_position': 0}```
Здесь:
* **id** - ID запроса, был передан при вызове get_echo
* **response** - ОК, если нет ошибок.
* **queue_position** - количество запросов в очереди до нашего запроса.

Второй ответ придет спустя некоторое время: \
```{'id': 'ID001', 'method': 'getEcho', 'error': 0, 'message': 'OK', 'expect_more_data': False, 'data': 'Hello!'}```
Здесь:
* **id** - ID запроса, был передан при вызове get_echo
* **method** - запрошеный метод API, во внутреннем, приближенном к MasstransitAPI формате (camelCase), getEcho в данном случае.
* **error** - код ошибки, 0 если все хорошо.
* **message** - сообщение об ошибке, 'OK' если все в порядке
* **expect_more_data** - если False, то это последнее сообщение от сервера по запросу с указанным ID (ID001),  больше данных не придет.
* **data** - словарь (dictionary), непосредственно данные, при выполнении сложных запросов masstransitAPI здесь будет находиться полученный от Яндекса JSON.