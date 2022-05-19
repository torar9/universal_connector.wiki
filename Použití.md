# Prostředí PlatformIO
Software na straně mikrokontroleru je dělaný v prostředí PlatformIO.

Toto prostředí je dostupné formou rozšíření ve vývojovém prostředí Visual Code.


# Hardware
Projekt je určený pro mikrokontrolery ESP32.

# Software a použití

## Oživení
Před nahráním firmwaru je nutné upravit konfigurační soubor **src/config.hpp** ve projektové složce.

Po zapojení mikrokontroleru ESP32 se vytvoří Wi-Fi Access-Point s názvem **ESP32-INSYS** (pokud nebylo změněno v konfiguračním souboru).

Po připojení na tento Access-Point bude k dispozici konfigurační prostředí na adrese **192.168.4.1**.

Na konfigurační stránce je potřeba vyplnit JSON formulář a odeslat kliknutím na tlačítko **Send**.

Formulář slouží pro připojení se na Wi-Fi a server.

```json
{
"ssid": "Wi-Fi ssid",
"passwd": "Wi-Fi password",
"mqtt_server": "192.168.0.38",
"mqtt_id": "esp32",
"mqtt_topic": "insys/data"
}
```

Využít lze i nastavení uložené v mikrokontroleru z konfiguračním souboru, v tomto případě klikněte na tlačítko **skip**.

![image](https://user-images.githubusercontent.com/16212013/169351143-54e668dd-1a38-4adb-895e-5457fd887e66.png)

## Implementace vlastního modulu

Pro přidání vlastního modulu je potřeba implementovat rozhraní GenericSensor ve složce **sensor/GenericSensor**.

Ve složce **mySensors** jsou příklady implementace rozhraní pro moduly HTU21D, PT1000 a analogový pin.

Rozhraní obsahuje tři metody:

- `measureAndStore()`

  Metoda získá a uloží aktuálně naměřenou hodnotu pro další práci s ní.

- `storeInto(DynamicJsonDocument& document)`

  Uloží uložené data z měření do JSON dokumentu.

- `storeInto(JsonArray& arr)`

  Uloží uložené data z měření do JSON pole.

Příklad implementace metody `storeInto(JsonArray& arr)`

```cpp
void HTU21DSensor::storeInto(JsonArray& arr)
{
    JsonObject measurement = arr.createNestedObject();
    
    measurement[F("sensor_name")] = SENSOR_NAME;
    measurement[F("temperature")] = temperature;
    measurement[F("humidity")] = humidity;
}
```

Výsledný JSON dokument:
```json
{
"sensor_name": "HTU21D",
"temperature": "22.56",
"humidity": "50.26"
}
```