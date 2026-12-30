# esphome_garagedoor

Garagentorsteuerung mit einem Raspberry Pi Pico W und ESPHome. Der Pico löst den Torantrieb über ein Relais aus, liest zwei Endschalter und schließt das Tor nach 5 Minuten automatisch. Die gesamte Konfiguration steht in [`rpi-garage.yaml`](rpi-garage.yaml).

## Hardware

- Raspberry Pi Pico W
- Relais am Tastereingang des Torantriebs
- zwei Endschalter, die im betätigten Zustand nach GND schalten

| Funktion | Pin |
| --- | --- |
| Relais | GPIO28 |
| Endschalter „offen“ | GPIO3 (interner Pull-up) |
| Endschalter „geschlossen“ | GPIO2 (interner Pull-up) |

## Funktionsweise

**Impulssteuerung:** Öffnen, Schließen und Stoppen lösen alle denselben Relaisimpuls von 800 ms aus. Was der Antrieb daraus macht, bestimmt er selbst. Die Position zwischen den Endschaltern wird aus der Laufzeit von 16 Sekunden geschätzt.

**Zeitüberschreitung:** Erreicht das Tor nach einem Befehl nicht innerhalb von 30 Sekunden den Endschalter, sendet ESPHome einen Stopp, also einen weiteren Impuls.

**Automatisches Schließen:**

1. Meldet der Endschalter „offen“, startet ein Timer von 5 Minuten.
2. Danach wird ein Schließbefehl gesendet und nach jeweils einer Minute wiederholt, bis der Endschalter „geschlossen“ anspricht.
3. Öffnet das Tor erneut vollständig, beginnt der Timer von vorn.
4. Der Button „Auto-Close abbrechen“ stoppt den Ablauf, bis das Tor das nächste Mal vollständig öffnet.

Bleibt das Tor auf halber Strecke stehen, ohne den Endschalter „offen“ zu erreichen, startet der Timer nicht.

> [!WARNING]
> Das Tor bewegt sich ohne Aufsicht. Die Konfiguration wertet weder Lichtschranke noch Hinderniserkennung aus; diese Schutzfunktionen muss der Torantrieb selbst mitbringen.

## Entitäten in Home Assistant

| Name | Typ | Bedeutung |
| --- | --- | --- |
| Garagentor | Cover | Tor öffnen, schließen, stoppen |
| Auto-Close abbrechen | Button | laufendes automatisches Schließen abbrechen |
| gate_opened | Binärsensor | Tor ist vollständig offen |
| gate_closed | Binärsensor | Tor ist vollständig geschlossen |
| Relay | Schalter | löst direkt einen Impuls aus |
| Status | Binärsensor | Verbindung zum Pico |

## Voraussetzungen

- ESPHome ab 2026.9.0 (wegen der OTA-Verschlüsselung)
- Home Assistant mit ESPHome-Integration

## Installation

1. Im Projektordner eine `secrets.yaml` anlegen. Sie wird von Git ignoriert.

   ```yaml
   wifi_ssid: "WLAN-Name"
   wifi_password: "WLAN-Passwort"
   rpi_garage__encryption_key: "Schlüssel aus openssl rand -base64 32"
   ```

2. Konfiguration prüfen:

   ```bash
   esphome config rpi-garage.yaml
   ```

3. Pico beim ersten Mal mit gedrückter BOOTSEL-Taste per USB anschließen und flashen, danach geht es über WLAN:

   ```bash
   esphome run rpi-garage.yaml
   ```

4. Das Gerät `rpi-garage` in Home Assistant hinzufügen.

## Absicherung

API und OTA sind verschlüsselt, weil darüber das Tor bedient und neue Firmware aufgespielt werden kann. Beide nutzen denselben Schlüssel `rpi_garage__encryption_key` aus der `secrets.yaml`:

```yaml
api:
  encryption:
    key: !secret rpi_garage__encryption_key

ota:
  - platform: esphome
    encryption:
```

Einen Schlüssel erzeugt zum Beispiel `openssl rand -base64 32`. Fragt Home Assistant beim Verbinden danach, denselben Schlüssel dort eintragen.

## Anpassen

- **Wartezeit bis zum Schließen:** `delay: 5min` im Skript `auto_close`.
- **Laufzeit des Tors:** `open_duration` und `close_duration` im Abschnitt `cover`.
- **Impulsdauer:** `delay: 800ms` beim Relais.

## Verwandtes Projekt

Das Wohnzimmer-Display liegt in [ESPHome-Display](https://github.com/basst22778/ESPHome-Display).
