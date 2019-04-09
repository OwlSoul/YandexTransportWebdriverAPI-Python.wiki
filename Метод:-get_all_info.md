### get_all_info (внутренняя команда - getAllInfo, функция Masstransit API - нет)
```get_all_info(url, query_id=None, blocking=True, timeout=0, callback=None):```

Универсальный метод, просто выдает все возможные методы по скормленому ему URL. В отличие от предыдущих методов, возвращавших уже готовый результат в виде словаря (dictionary), этот метод возвращает массив из словарей следующего вида:

```
[
{"method": "getRouteInfo", "data": dictionary_containing_get_route_info_data},
{"method": "getVehiclesInfo", "data": dictionary_containing_get_vehicles_info_data},
{"method": "getVehiclesInfoWithRegion", "data": dictionary_containing_get_vehicles_info_with_region_data},
{"method": "getLayerRegions", "data": dictionary_containing_get_layer_regions_data}
]
```

То есть он возвращает просто все методы, которые смог найти. Если не нашел ничего, связанного с Яндексом и его MassTransit API - злобно кинет исключение.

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
result = proxy.get_all_info(url)
# Вывести полученные методы и размеры ответа по каждому из них
for entry in result:
    print(entry['method'], len(str(entry['data'])))

```

Результат:
```
getRouteInfo 115217
getLayerRegions 28532
getVehiclesInfo 3979
getVehiclesInfoWithRegion 3979
```
