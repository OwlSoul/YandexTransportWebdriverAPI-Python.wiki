# Добро пожаловать в Wiki проекта YandexTransportWebdriverAPI-Python!

Yandex Transport Webdriver API - cвоеобразное "API" для доступа к данным Яндекс Транспорт (Masstransit API), предназначено для работы в паре с YandexTransportProxy.

## Описание использоуемых методов:
### Методы не связанные с Yandex Transport/Masstransit API
* [get_echo](https://github.com/OwlSoul/YandexTransportWebdriverAPI-Python/wiki/%D0%9C%D0%B5%D1%82%D0%BE%D0%B4:-get_echo) - Тестовый метод, получение "echo" сообщения. Не является методом Яндекс, служит для понимания принципа работы прокси-сервера и его проверки
### Методы непосредственно связаные с Yandex Transport/Masstransit API
Все методы могут работать как в синхронном (блокирующем), так и в асинхронном (неблокирующем) режимах.
* [get_stop_info](https://github.com/OwlSoul/YandexTransportWebdriverAPI-Python/wiki/%D0%9C%D0%B5%D1%82%D0%BE%D0%B4:-get_stop_info) - получение информации об остановке (проходящие маршруты, расчетное время прибытия и т.д.)
* [get_route_info](https://github.com/OwlSoul/YandexTransportWebdriverAPI-Python/wiki/%D0%9C%D0%B5%D1%82%D0%BE%D0%B4:-get_route_info) - получение информации о маршруте (траектория маршрута, остановки и т.д.)
* [get_vehicles_info](https://github.com/OwlSoul/YandexTransportWebdriverAPI-Python/wiki/%D0%9C%D0%B5%D1%82%D0%BE%D0%B4:-get_vehicles_info) - получение информации о транспорте на маршруте (в основном координаты транспорта и его траектории)
* [get_vehicles_info_with_region](https://github.com/OwlSoul/YandexTransportWebdriverAPI-Python/wiki/%D0%9C%D0%B5%D1%82%D0%BE%D0%B4:-get_vehicles_info_with_region) - получение информации о транспорте на маршруте, вместе с информацией о регионе
* [get_layer_regions](https://github.com/OwlSoul/YandexTransportWebdriverAPI-Python/wiki/%D0%9C%D0%B5%D1%82%D0%BE%D0%B4:-get_layer_regions) - никто не знает что оно делает
* [get_all_info](https://github.com/OwlSoul/YandexTransportWebdriverAPI-Python/wiki/%D0%9C%D0%B5%D1%82%D0%BE%D0%B4:-get_all_info) - универсальный метод, получить все возможные данные Yandex Masstransit API по запрошенному URL.