# Prostředí PlatformIO
Software na straně mikrokontroleru je dělaný v prostředí PlatformIO.

Toto prostředí je dostupné formou rozšíření ve vývojovém prostředí Visual Code.


# Hardware
Projekt je určený pro mikrokontrolery ESP32.

## Software a použití

Pro přidání vlastního modulu je potřeba implementovat rozhraní GenericSensor ve složce **sensor/GenericSensor**.

Ve složce **mySensors** jsou příklady implementace rozhraní pro moduly HTU21D, PT1000 a analogový pin.

Rozhraní obsahuje tři metody:

- **measureAndStore()**

  Metoda získá a uloží aktuálně naměřenou hodnotu pro další práci s ní.

- **storeInto(DynamicJsonDocument& document)**

  Uloží uložené data z měření do JSON dokumentu.

- **storeInto(JsonArray& arr)**

  Uloží uložené data z měření do JSON pole.