# Jura Z5 – ESPHome-Basisversion mit WebUI

Diese Version baut auf [Henrik-Aalto/esphome-jura-component](https://github.com/Henrik-Aalto/esphome-jura-component) auf (ursprünglich von [ryanalden/esphome-jura-component](https://github.com/ryanalden/esphome-jura-component)) und ist auf die **Jura Z5** mit ESP8266/D1 mini zugeschnitten.

Die Basisversion konzentriert sich auf Ein/Aus, getrennte Pflegeprogramme, Autospülen-Schalter und ein zuschaltbares Log. Bezugs-Buttons und Zähler sind bewusst **nicht** enthalten.

## Funktionen

- Ein/Aus über Home Assistant (`AN:01` / `AN:02`)
- **Echter Powerstatus** über das `HZ:`-Feld-0-Muster (Polling alle 2 s) statt optimistischem Schalter
- Heizdiagnose: Rohwerte der Kaffee-/Milchheizung und Trend-Binärsensor „Jura Heizt“
- Fünf getrennte Pflegeprogramme: Spülen, Milchsystem spülen, Ausschaltspülung, Reinigen, Entkalken
- Status: Auffangschale, Wassertank, Spül-/Pflegeanforderung, Heizt, Bereit
- WebUI mit Power, Pflege-Buttons, Autospülen-Schaltern, Diagnose, Live-Log (zuschaltbar) und freier Kommandozeile
- Autospülen beim Ausschalten getrennt für links (Kaffeeauslauf) und Mitte (Milchsystem) schaltbar
- Keine Zähler und keine Bezugs-Buttons in dieser Basisversion

## Autospülen beim Ausschalten

Vor `AN:02` werden die ausgewählten Spülungen in die Befehlswarteschlange gelegt:

| Schalter | Default | Befehl | Auslauf |
| --- | --- | --- | --- |
| Autospülen links | **aus** | `FA:02` | linker Kaffeeauslauf |
| Autospülen Mitte | **an** | `FA:0C` | Milchsystem / Mitte |

Links ist absichtlich standardmäßig aus: Steht ein Glas unter dem linken Auslauf, kann die Spülung spritzen. Wenn links gespült werden soll, vorher ein Glas unterstellen und den Schalter im WebUI einschalten. Die Mitte ist standardmäßig an, weil dort nichts im Weg steht.

## Powerstatus über `HZ:`

Die Komponente fragt alle 2 Sekunden `HZ:` ab. Auf der Z5 ist das erste HZ-Feld **nicht** eindeutig für den Powerstatus:

| Zustand | HZ-Feld 0 | HZ-Feld 7 |
| --- | --- | --- |
| aus/Standby | `110001100000` | `0x42` |
| an, bereit | `110000100000` | `0x41` |
| an, Spülung nötig | `010101110000` | `0x42`/`0x43` |

Power wird aus dem Muster von **HZ-Feld 0** gelesen: Nur Standby hat die Bits 0, 1, 5 und 6 gesetzt (`0xC60`). Bereitschaft (`0xC20`) und „an, Spülung nötig“ (`0x570`) sind an. Feld 7 ist nur Diagnose; Bit 1 zeigt die Spül-/Pflegeanforderung. Feld 0 Bit 6 allein ist **nicht** der Powerstatus.

Nach einem Power-Befehl gibt es eine Schonfrist: Nach `AN:01` wird ein noch gemeldetes „aus“ bis zu 20 s ignoriert, nach `AN:02` ein noch gemeldetes „an“ bis zu 30 s. Das verhindert ein kurzes Zurückspringen des Schalters, besonders beim Ausschalten mit vorheriger Spülung.

Falls die Z5 `HZ:` nicht beantwortet, zeigt der Rohzustand `keine Antwort`; der Schalter bleibt beim zuletzt gesendeten Zustand. Es wird nicht alle 2 s eine Warnung geloggt.

## Heizstatus

`HZ:`-Feld 4 und Feld 5 sind die Rohwerte der Kaffee- bzw. Milchheizung. Sie werden als `Jura Kaffee-Heizer Rohwert` und `Jura Milch-Heizer Rohwert` veröffentlicht. `Jura Heizt` ist ein Trend-Binärsensor: Er wird bei eingeschalteter Maschine aktiv, sobald sich einer der Rohwerte ändert, und nach 15 s ohne Änderung wieder inaktiv. Währenddessen zeigt `Jura Status` den Wert „Heizt“.

Die Rohwerte sind ADC-Werte, **keine** kalibrierten Temperaturen in °C. Für HA-Routinen sind die Änderungen und der Binärsensor gedacht; die exakte Skalierung ist noch nicht vermessen.

## Befehle

Die Z5 gehört zur Generation 5 (TOP-tronic) und ist protokollseitig näher an J6/J5 als an neueren Modellen (Z10/F90). Die `FA`-Codes sind **modellabhängig** und für die Z5 noch nicht vollständig bestätigt. Die Defaults sind vorläufig; vor dem ersten Pflege-Test bitte prüfen und bei Bedarf die Substitutions in `jura_z5.yaml` anpassen.

| Funktion | Substitution | Default | Hinweis |
| --- | --- | --- | --- |
| Einschalten | `cmd_power_on` | `AN:01` | Weckwirkung aus dem Standby noch nicht bestätigt |
| Ausschalten | `cmd_power_off` | `AN:02` | ohne Spülen; `FA:01` = aus inkl. Spülen |
| Spülen | `cmd_rinse` | `FA:02` | J5: Spülen; Z5 unbestätigt |
| Milchsystem spülen | `cmd_milk_rinse` | `FA:0C` | J5: Pflege; Z5 unbestätigt |
| Ausschaltspülung | `cmd_off_rinse` | `FA:0E` | J6: Menü; Z5 unbestätigt |
| Reinigen | `cmd_clean` | `FA:0D` | J6: Menü; Z5 unbestätigt |
| Entkalken | `cmd_descale` | `FA:1F` | Z5 unbestätigt |

Auf der Z5 verlangt die Maschine nach dem Einschalten zuerst eine **Startspülung** (Kaffeeauslauf). Die **Cappuccino-Spülung** wird erst nach einem Milchbezug angefordert. Ein automatisches Milchspülen direkt beim Einschalten ist daher nicht belegt.

Für eigene Tests gibt es die Text-Entity **„Jura Kommando“**: Befehl eingeben (z. B. `FA:09`), wird direkt gesendet. Alternativ in den Substitutions ändern und neu flashen.

## Hardware

Wemos D1 mini am 7-poligen Jura-Serviceport über einen 3,3-V-↔-5-V-Pegelwandler. Der D1 mini wird von der Jura versorgt. Bei Problemen TX/RX tauschen.

```
Jura Serviceport          D1 mini
   TX  ── Level Shifter ── RX (GPIO2)
   RX  ── Level Shifter ── TX (GPIO14)
   GND ────────────────── GND
   5V  ────────────────── 5V
```

Die Pins sind in `jura_z5.yaml` über `jura_tx_pin` / `jura_rx_pin` konfigurierbar.

## Installation

1. `credentials.example.yaml` nach `secrets.yaml` kopieren und ausfüllen:
   ```bash
   cp credentials.example.yaml secrets.yaml
   ```
2. Kompilieren und flashen:
   ```bash
   esphome run jura_z5.yaml
   ```
3. In Home Assistant über die ESPHome-Integration hinzufügen.

`use_address` ist absichtlich nicht gesetzt; das Gerät ist über mDNS als `jura-coffee.lan` erreichbar. Bei DHCP-Wechseln empfiehlt sich eine DHCP-Reservierung im Router.

## WebUI

Nach dem Flashen: `http://jura-coffee.lan` (oder die aktuelle IP).

Die Seite zeigt:

- Power-Schalter und Status (Heizt / Bereit / Aus / Schale / Tank / Spülen)
- Heiz-Rohwerte und `Jura Heizt`
- Autospülen-Schalter für links und Mitte
- Fünf Pflege-Buttons
- Diagnose (`IC`-Bits, HZ-Felder, Firmware, HZ-Rohzustand, Ereignisse)
- Live-Log, das per Schalter wirklich gestartet/gestoppt wird
- Freies Kommandofeld

## Verifizierte Statusbits

Per Trigger-Test an einer Z5 bestätigt:

| Bit | Bedeutung |
| --- | --- |
| `A`-Bit4 = 1 | Auffangschale fehlt/voll |
| `B`-Bit5 = 1 | Wassertank fehlt/leer |
| `B`-Bit4 = 1 | Spül-/Pflegeanforderung |

Nicht ausgewertet, weil nicht bestätigt: `A`-Bit2, `B`-Bit3, `B`-Bit6, `C`. `B`-Bit3 ist **kein** Standby-Bit. `B`-Bit7 = 1 bedeutet nur, dass die Maschine antwortet.

## Grenzen

- Bohnen- und Filtermeldungen sind nicht lesbar; es werden keine geratenen Werte angezeigt.
- Der Powerstatus über HZ-Feld 0 ist an der Z5 für Standby, Bereitschaft und „Spülung nötig“ beobachtet; ein sauberer Aus-Test nach dem Flashen steht noch aus.
- Die Heiz-Rohwerte sind ADC-Werte, keine °C; die Skalierung ist nicht vermessen.
- Ohne HZ-Antwort bleibt der Schalter beim zuletzt gesendeten Zustand.
- Die `FA`-Codes für Pflegeprogramme können je nach Z5-Firmware/Modell abweichen.
- Ein automatisches Milchspülen direkt beim Einschalten ist auf der Z5 nicht belegt.
- `FA:0E` ist nicht eindeutig belegt.
- Keine Zähler und keine Bezugs-Buttons in dieser Basisversion.

## Legacy: Jura Impressa J6

Die ursprüngliche J6-Implementierung bleibt erhalten:

- `jura_coffee.h`, `jura_coffee.yaml`
- `generate_esphome_jura_yaml.py` (erzeugt UART-Sequenzen, benötigt `bitarray`)

Bekannte J6-Befehle (Software `TY: PIM V01.01`, `TL: LOADER V3.0`):

| Befehl | Aktion |
| --- | --- |
| `AN:01` | Einschalten |
| `AN:02` | Ausschalten |
| `FA:01` | Ausschalten inkl. Spülen |
| `FA:02` | Wasser aufheizen |
| `FA:03` | Wasser aufheizen & Dampf |
| `FA:06` | Heißwasser |
| `FA:07` | 1 Espresso |
| `FA:08` | 2 Espressi |
| `FA:09` | 1 Kaffee |
| `FA:0A` | 2 Kaffees |
| `FA:0C` | Menü (RINSE zuerst) |
| `FA:0D` / `FA:0E` | Menü-Zyklus |

Die J6-Version nutzt einen „Optimistic / Assumed State“-Template-Switch, da der echte Power-Zustand nicht auslesbar ist.

## Credits

- Ursprüngliches Projekt: [ryanalden/esphome-jura-component](https://github.com/ryanalden/esphome-jura-component)
- Dieses Fork-Repository: [Henrik-Aalto/esphome-jura-component](https://github.com/Henrik-Aalto/esphome-jura-component)
- Protokoll-Infos: [hn/jura-coffee-machine](https://github.com/hn/jura-coffee-machine) sowie die Diskussionen im Home-Assistant-Forum.
- `HZ:`-Powerstatus: eigene Messungen an der Z5 (Feld 0, Standby-Muster `0xC60`); sauberer Aus-Test nach dem Flashen steht noch aus.
- Heizdaten: `HZ:`-Felder 4 und 5 gemäß juramote-/J6-Protokolldokumentation.
- Modellabhängige `FA`-Codes: J6/J5-Referenzen aus [ryanalden/esphome-jura-component](https://github.com/ryanalden/esphome-jura-component) und Berichte zu F9/J5.
