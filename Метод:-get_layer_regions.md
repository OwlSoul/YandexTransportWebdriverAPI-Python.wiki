### get_layer_regions (внутренняя команда - getLayerRegions, функция Masstransit API - getLayerRegions)
```get_layer_regions(url, query_id=None, blocking=True, timeout=0, callback=None):```

"Runnung Gag" этого проекта в том что не ясно за что оно отвечает. Это самый часто вызываемый метод, и он принаджежит Masstransit API, так что он добавлен сюда, но что именно оно делает - пока загадка. Для работы с информацией о транспорте и остановках эта штука вроде и не нужнаЮЮ остальные методы отлично справляются.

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
result = proxy.get_layer_regions(url)
```