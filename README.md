# OpenHAB Multi-Protocol Gateway

Цей проект демонструє **Multi-Protocol Gateway** на OpenHAB, який об’єднує MQTT та Zigbee пристрої з єдиним REST API та UI.

---

## Архітектурна діаграма

```mermaid
graph LR
    MQTT[MQTT Sensors] --> OpenHAB
    Zigbee[Zigbee Devices] --> OpenHAB
    OpenHAB --> REST[REST API]
    OpenHAB --> UI[Main UI Dashboard]
    OpenHAB --> MQTT_Pub[Publish Zigbee state to MQTT]
    Motion -->|Rules| ZigbeeLight
    Temperature -->|Rules| Thermostat
    ZigbeeSwitch -->|Rules| ZigbeeLight
```

## Встановлення та запуск
1. Встановити OpenHAB 4.x (Windows / Linux / Mac).
2.Встановити Mosquitto (MQTT Broker).
3. Скопіювати файли конфігурації в каталог OpenHAB conf/ та addons/.
4. Запустити OpenHAB:
```bash
start.bat
```
5. Відкрити браузер: http://localhost:8080
6. Перевірити в Settings → Things, що всі пристрої ONLINE.

## Протокольна трансформація

| Джерело         | Приймач       | Механізм                   |
|-----------------|---------------|----------------------------|
| MQTT Sensor     | OpenHAB Item  | Binding + stateTopic       |
| OpenHAB Item    | ZigbeeLight   | Rule + sendCommand         |
| ZigbeeLight     | MQTT Broker   | Rule + publishMQTT         |
| Temperature     | Thermostat    | Rule + postUpdate          |

## REST API
Отримати стан Item:
```bash
GET http://localhost:8080/rest/items/Temperature
```
Керування світлом:
```bash
POST http://localhost:8080/rest/items/ZigbeeLight
Content-Type: text/plain
Body: ON
```
Керування вимикачем:
```bash
POST http://localhost:8080/rest/items/ZigbeeSwitch
Content-Type: text/plain
Body: OFF
```
## Тестування та демонстрація
1. MQTT сенсори оновлюють стан → відображається в UI.
2. Motion ON → автоматично вмикає ZigbeeLight.
3. ZigbeeLight змінює стан → публікується в MQTT.
4. ZigbeeSwitch → керує ZigbeeLight.
5. Temperature → синхронізується з Thermostat.
