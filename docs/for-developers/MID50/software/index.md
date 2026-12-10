## VESC Motorsteuergerät/Inverter

Der VESC ist mit der Open-Source-Software **[VESC Tool](https://vesc-project.com/)** konfigurierbar. Änderungen an der Konfiguration dürfen ausschließlich innerhalb der gesetzlich zulässigen Grenzen vorgenommen werden! – diese werden durch **Malcolm, eine zus. Platine auf dem Inverter**, überwacht und durchgesetzt.

MID50-spezifische Funktionen (z.B. Leistungsregelung, Verarbeitung von Sensorsignalen und Steuerlogik) sind mittels **LispBM** implementiert – einer Lisp-Variante, die direkt auf dem VESC ausgeführt wird. Die allgemeine Dokumentation dazu findet sich im [LispBM README von Benjamin Vedder auf GitHub](https://github.com/vedderb/bldc/blob/master/lispBM/README.md#gpio).
Das [LispBM Projekt](https://www.lispbm.com/lispbm-reference-manual/html/) ist eine von Benjamin Vedder entwickelte, schlanke Lisp-Implementierung, die speziell für Microcontroller ausgelegt ist. Im VESC-Ökosystem ermöglicht LispBM es Entwicklern, eigene Steuerlogik direkt auf dem Inverter zu scripting – ohne Firmware-Neukompilierung, live über das VESC Tool ladbar und ausführbar. Damit lässt sich das Verhalten des Antriebs flexibel erweitern, z.B. durch benutzerdefinierte Regelkreise, Sensorauswertung oder Schnittstellenlogik.
Außerdem gibt es ein [LispBM GPT](https://chatgpt.com/g/g-6941305180a08191a2ac14a97ffe1bf4-vesc-lispbm-gpt), welches das mit KI unterstützte LispBM Software entwickeln ermöglicht.

### Verbindung mit VESC Tool herstellen

Um das VESC Tool mit dem Steuergerät zu verbinden, muss das Endgerät zunächst mit dem WLAN des Antriebsmoduls verbunden werden:

- **Netzwerkname:** VESC SR WIFI
- **Passwort:** `vescSRwifi`

Anschließend kann im VESC Tool eine Verbindung über WLAN hergestellt werden.

### CAN-IDs im Auslieferungszustand

Die Steuergeräte im Antriebsmodul sprechen sich gegenseitig über feste CAN-IDs an. Diese Werte dürfen nicht geändert werden, sonst erreicht Malcolm das Motorsteuergerät nicht mehr und das Fahrzeug ist nicht mehr sicher nutzbar.

| Gerät | CAN-ID (VESC ID) |
|---|---|
| VESC Motorsteuergerät | 15 |
| VESC Express (WLAN/Bluetooth) | 2 |
| Malcolm | 7 |

Die CAN-Baudrate ist 500 kBit/s.

Wurde die ID des Motorsteuergeräts verstellt, lässt sie sich im VESC Tool unter **App Settings → General → VESC ID** wieder auf 15 setzen (danach **Write App Configuration**). Das Motorsteuergerät bleibt dafür über die WLAN-Verbindung erreichbar: Der CAN-Scan im VESC Tool findet es auch unter der geänderten ID.