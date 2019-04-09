### get_vehicles_info_with_region (внутренняя команда - getVehiclesInfoWithRegion, функция Masstransit API - getVehiclesInfoWithRegion)
```get_vehicles_info(url, query_id=None, blocking=True, timeout=0, callback=None):```

Получение информации о транспорте на маршруте по URL, с дополнительной информацией о регионе. Возможно скоро полностью сменит предыдущий метод.

Параметры:
* **url** - url остановки.
* **query_id** - см. общие параметры для всех функций.
* **blocking** - см. общие параметры для всех функций.
* **timeout** - см. общие параметры для всех функций.
* **callback** - см. общие параметры для всех функций.
get_stop_info 
Пример использования, синхронный режим :

```
import json
from yandex_transport_webdriver_api import YandexTransportProxy

# Прокси-сервер находится на 172.17.0.1:25555
proxy = YandexTransportProxy('172.17.0.1', 25555)
url = "https://yandex.ru/maps/213/moscow/?masstransit%5BrouteId%5D=B_tramway_default"
result = proxy.get_vehicles_info_with_region(url)
```