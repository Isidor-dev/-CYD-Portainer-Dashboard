# CYD Portainer Monitor

Ein kompaktes Docker- und Portainer-Monitoring-Dashboard für das **ESP32-2432S028 / Cheap Yellow Display (CYD)** mit 2,8-Zoll-TFT und resistivem Touchscreen. Das Projekt basiert auf Arduino und zeigt Docker-Container mehrerer in Portainer eingebundener Umgebungen.

> **Projektstatus:** Hobbyprojekt / Entwicklungsstand. Hardwarevarianten und Portainer-Edge-Modi können Anpassungen erfordern.

## Funktionen

- Querformat **320 × 240 Pixel**, schwarzes Dashboard mit dunkelgrauen Kacheln.
- **Seite 1:** Gesamtübersicht mit Anzahl der erreichbaren/abgefragten Hosts und Container (Total, Running, Other) sowie Hostkacheln.
- **Folgeseiten:** bis zu sechs Container pro Seite in einem **2-Spalten-×-3-Reihen-Raster**.
- Grüne, gelbe und rote Statusmarkierungen für Containerzustände.
- Touch links: vorherige Seite; Touch rechts: nächste Seite; umlaufende Navigation.
- **Kein automatischer Seitenwechsel.** Datenabfrage etwa alle 10 Sekunden; bei unverändertem Daten-Fingerabdruck kein Neuzeichnen.
- Portainer-Endpunkte für lokalen Docker (Typ 1), Docker Agent (Typ 2) und Docker Edge Agent (Typ 4).
- WLAN-Reconnect und serielle Diagnoseausgaben.

## Hardware und Voraussetzungen

- ESP32-2432S028 bzw. kompatible CYD-Variante (2,8-Zoll-TFT, Touchcontroller XPT2046).
- USB-Datenkabel, WLAN im selben zugelassenen Netzbereich wie der Portainer-Server.
- Portainer CE/BE mit bereits eingerichteten Docker-Umgebungen und einem autorisierten **API-Zugriffstoken**.
- Arduino IDE 2.x und das Boardpaket **esp32 by Espressif Systems**; Boardauswahl: **ESP32 Dev Module**.
- Bibliotheken: **TFT_eSPI** (Bodmer), **ArduinoJson v7** (Benoit Blanchon), **XPT2046_Touchscreen** (Paul Stoffregen). WiFi, HTTPClient und SPI kommen aus dem ESP32-Boardpaket.

## Einrichtung (Windows / Arduino IDE)

1. Arduino IDE öffnen; **esp32** von Espressif über den Boardverwalter installieren.
2. Über die Bibliotheksverwaltung **TFT_eSPI**, **ArduinoJson** und **XPT2046_Touchscreen** installieren.
3. `TFT_eSPI/User_Setup.h` für die tatsächliche CYD-Revision konfigurieren. Bei der verbreiteten ILI9341-Variante werden u. a. Display-MOSI `13`, SCLK `14`, CS `15`, DC `2`, RST `-1` und Backlight `21` verwendet. Andere Varianten benötigen eventuell ST7789 und andere Inversions-/Farbreihenfolge-Einstellungen. Nur einen Displaytreiber aktivieren.
4. Bei ESP32 Core 4.0.0 und einer TFT_eSPI-Version mit dem Fehler `HSPI_HOST was not declared` entweder eine kompatible TFT_eSPI-Version verwenden oder, falls für die verwendete Version nötig, das bekannte Workaround in `User_Setup.h` ergänzen:

    ```cpp
     #ifndef HSPI_HOST
     #define HSPI_HOST SPI2_HOST
     #endif
     #ifndef VSPI_HOST
     #define VSPI_HOST SPI3_HOST
     #endif
     ```

5. Vor dem Kompilieren lokal die folgenden Platzhalter im Sketch ausfüllen:
   
   ```cpp
   const char* WIFI_SSID = "DEIN_WLAN";
   const char* WIFI_PASS = "DEIN_PASSWORT";
   const char* PORTAINER_URL = "http://PORTAINER_IP:PORT";
   const char* API_KEY = "DEIN_API_TOKEN";
   ```
6. Unter **Werkzeuge → Upload Speed** bei Problemen zunächst `115200` wählen; kompilieren und hochladen.
7. Seriellen Monitor mit **115200 Baud** öffnen. WLAN-Status, HTTP-Codes, Host-IDs, API-Fehler und Touch-Koordinaten prüfen.

### TFT-Farben und Displayausrichtung

- Display-Querformat: `tft.setRotation(1)`.
- Schwarzer Hintergrund: `BG = TFT_BLACK`.
- Falls Schwarz weiß erscheint oder Farben invertiert sind: `INVERT_COLORS` testweise wechseln und die `User_Setup.h` der tatsächlichen Displayrevision kontrollieren.

### Touch-Anschlüsse

| Signal | ESP32-GPIO |
| --- | ---: |
| Touch CS | 33 |
| Touch IRQ | 36 |
| Touch CLK | 25 |
| Touch MOSI | 32 |
| Touch MISO | 39 |

Das Touchpanel wird auf einem separaten SPI-Bus initialisiert (`SPIClass touchSPI(VSPI)` mit `touchSPI.begin(25, 39, 32, 33)`). Vorläufige Rohwertgrenzen im Sketch: `TOUCH_X_MIN=300`, `TOUCH_X_MAX=3800`. Wenn Links/Rechts nicht stimmt: `TOUCH_SWAP_XY` bzw. `TOUCH_REVERSE_X` einzeln testen und Rohwerte über den seriellen Monitor kalibrieren. Unterschiedliche Platinen benötigen unterschiedliche Werte.

## API-Anbindung

Portainer wird ausschließlich lesend über folgende GET-Endpunkte verwendet:

```text
GET /api/endpoints?excludeSnapshots=true
GET /api/endpoints/{id}/docker/containers/json?all=true
```

Die Authentifizierung erfolgt im HTTP-Header `X-API-Key`. Die API-Antworten werden mit ArduinoJson verarbeitet. Bei normalen Docker-Agenten dient das Feld `Status` zur Erreichbarkeitsprüfung, bei Edge Agents `Heartbeat`. Achtung: **Edge-Agent-Heartbeat bedeutet nicht automatisch, dass der Echtzeit-Docker-API-Proxy verfügbar ist**. Standard-Edge-Agents können abhängig von einem Tunnel sein; Edge Async bietet keinen direkten Echtzeit-Tunnel. Ein `API FEHLER` auf der Hostseite ist daher möglich, obwohl der Host eingecheckt hat.

## Bedienung

| Anzeige | Inhalt / Aktion |
| --- | --- |
| Seite 1 | Gesamtübersicht: Total, Running, Other und Hoststatus |
| Seiten ab 2 | Bis zu sechs Containerkacheln pro Hostseite |
| Touch linke Bildschirmhälfte | Eine Seite zurück |
| Touch rechte Bildschirmhälfte | Eine Seite weiter |
| Automatisches Refresh | Daten alle 10 Sekunden abrufen; kein automatischer Seitenwechsel |

**Beachte:** Die Summen beruhen auf erfolgreich abgefragten Hosts; bei API-Fehlern kann die Gesamtzahl unvollständig sein. In der Übersicht sind laut aktuellem Sketch bis zu vier Hosts vorgesehen, aber die zweite Reihe muss bei mehr als zwei Hosts grafisch angepasst werden, damit sie nicht mit der Fußzeile überlappt.

## Bekannte Grenzen

- Bis zu **6 Hosts**, höchstens **60 gespeicherte und dargestellte Container je Host**; ein größerer Bestand wird nicht vollständig angezeigt.
- Containerzustand wird über das Docker-Feld `State` ermittelt; ein separater Docker-Health-Check (`healthy`/`unhealthy`) wird derzeit nicht ausgewertet.
- Auf dem ESP32 kann ein Zurücksetzen/Zwischenzeichnen einer ganzen Seite beim Touch-Wechsel oder Statuswechsel kurz sichtbar sein. Bei unveränderten Daten wird der Neuaufbau vermieden. Sprites bzw. partielle Updates wären mögliche Verbesserungen.
- Hostreihenfolge und Containerreihenfolge entsprechen den API-Antworten; es findet keine Sortierung statt.
- **HTTP ohne TLS** überträgt den API-Key unverschlüsselt. Ausschließlich in einem vertrauenswürdigen, isolierten Netzwerk verwenden. Für öffentliche/unvertrauenswürdige Netze TLS bzw. einen gesicherten Vermittlungsdienst einsetzen.
- Keine Schreib- oder Steuerbefehle an Container implementiert.

## Fehlerbehebung

| Symptom | Prüfung |
| --- | --- |
| `HTTP -5` | Richtigen HTTP-Port und tatsächlich verwendetes Protokoll prüfen; serielles Log ansehen. |
| HTTP 401/403 | API-Key und Benutzerrechte auf die Portainer-Umgebungen prüfen. |
| Edge Agent ohne Container | Endpoint-Typ 4, `Heartbeat`, Portainer-Tunnel/Async-Modus und API-Fehlermeldung prüfen. |
| Weißes Display / falsche Farben | TFT_eSPI-Displaytreiber, Hardware-Pins und Farbinversion prüfen. |
| Touch reagiert falsch | Rohwerte bei 115200 Baud ausgeben, Achsentausch/Umkehr/Kalibrierung anpassen. |
| Display flackert | Prüfen, ob vor jedem Refresh `fillScreen()` ausgelöst wird; anhand der Datensignatur nur bei Änderungen neu zeichnen. |


## Quellen und Dank

- [Portainer API-Dokumentation](https://docs.portainer.io/api/docs)
- [Portainer API-Zugriff](https://docs.portainer.io/api/access)
- [Arduino IDE](https://www.arduino.cc/en/software)
- [TFT_eSPI](https://github.com/Bodmer/TFT_eSPI) (Bodmer)
- [ArduinoJson](https://arduinojson.org/) (Benoit Blanchon)
- [XPT2046_Touchscreen](https://github.com/PaulStoffregen/XPT2046_Touchscreen) (Paul Stoffregen)


