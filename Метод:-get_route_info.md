### get_route_info (внутренняя команда - getRouteInfo, функция Masstransit API - getRouteInfo)
```get_route_info(url, query_id=None, blocking=True, timeout=0, callback=None):```

Получение информации о маршруте по URL.

Параметры:
* **url** - url остановки.get_stop_info 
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
url = "https://yandex.ru/maps/213/moscow/?masstransit%5BrouteId%5D=B_tramway_default"
result = proxy.get_route_info(url)
# Вытаскиваем назвение первой остановки на маршруте
stop_name = result['data']['features'][0]['features'][0]['properties']['name']
print("1st stop: ", stop_name)
```

Результат:
```
1st stop:  Курский вокзал
```
----

### get_vehicles_info (внутренняя команда - getVehiclesInfo, функция Masstransit API - getVehiclesInfo)
```get_vehicles_info(url, query_id=None, blocking=True, timeout=0, callback=None):```

Получение информации о транспорте на маршруте по URL.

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
url = "https://yandex.ru/maps/213/moscow/?masstransit%5BrouteId%5D=B_tramway_default"
result = proxy.get_vehicles_info(url)
```