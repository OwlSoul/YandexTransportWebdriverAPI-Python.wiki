### get_stop_info (внутренняя команда - getStopInfo, функция Masstransit API - getStopInfo)
```get_stop_info(url, query_id=None, blocking=True, timeout=0, callback=None):```

Получение информации об остановке по URL.

Параметры:
* **url** - url остановки.
* **query_id** - см. общие параметры для всех функций.
* **blocking** - см. общие параметры для всех функций.
* **timeout** - см. общие параметры для всех функций.
* **callback** - см. общие параметры для всех функций.

Пример использования, синхронный режим :

```
import json
from yandex_transport_webdriver_api import YandexTransportProxy

# Прокси-сервер находится на 172.17.0.1:25555
proxy = YandexTransportProxy('172.17.0.1', 25555)
url = "https://yandex.ru/maps/213/moscow/?masstransit[stopId]=stop__9643291"
result = proxy.get_stop_info(url)
# Вытаскиваем координаты остановки
coords = result['data']['geometries'][0]['coordinates']
print("Stop coordinates: ", coords)
```

Результат:
```
Stop coordinates:  [37.678450655, 55.772332049]
```

Пример использования, асинхронный режим:

```
import time
import json
from yandex_transport_webdriver_api import YandexTransportProxy

def callback_fun(data):
    if 'data' in data:
        result = data['data']
        # Вытаскиваем координаты остановки
        coords = result['data']['geometries'][0]['coordinates']
        print("Stop coordinates: ", coords)

# Прокси-сервер находится на 172.17.0.1:25555
proxy = YandexTransportProxy('172.17.0.1', 25555)
url = "https://yandex.ru/maps/213/moscow/?masstransit[stopId]=stop__9643291"
result = proxy.get_stop_info(url, query_id='ID001', blocking=False, callback=ca$
print("Async function terminated!")
# Пусть основной поток немного подождет. 
time.sleep(20)
```

Результат:
```
Async function terminated!
Stop coordinates:  [37.678450655, 55.772332049]
```