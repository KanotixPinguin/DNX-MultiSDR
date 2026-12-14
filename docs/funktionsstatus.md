# Funktionsstatus — was ist umgesetzt, was nicht

Diese Seite zeigt ehrlich den Stand der Beta (November 2026). Jede Zeile hat einen
Status:

- **umgesetzt** — im Programm vorhanden und im Betrieb genutzt
- **teilweise** — vorhanden, aber mit Einschränkungen (steht jeweils dabei)
- **in Vorbereitung** — Code oder Test-Build existiert, im Betrieb noch nicht freigegeben
- **geplant** — noch nicht umgesetzt

Die Liste bezieht sich auf den Stand der Beta. Sie wird bei jeder größeren Änderung
angepasst.

## Empfangsgeräte

| Gerät | Status | Anmerkung |
|---|---|---|
| RTL-SDR Blog V3 (RTL2838) | umgesetzt | Hauptgerät der Beta. Empfang über librtlsdr im nativen DSP-Worker. |
| Airspy R2 | in Vorbereitung | Treiber-Schicht gebaut und im Test-Build kompiliert. Ohne angeschlossenes Gerät nicht geprüft. Noch nicht in der Gerätekonfiguration des laufenden Systems eingebunden, daher im Programm noch nicht nutzbar. Die Samplerate muss ein Wert sein, den der Airspy kann (z. B. 2,5 MS/s); der Standardwert 2,048 MS/s für ADS-B wird damit nicht unterstützt. |
| HackRF | geplant | Kein Treiber im Worker. |
| SDRplay | geplant | Kein Treiber im Worker. |
| BladeRF | geplant | Kein Treiber im Worker. |
| LimeSDR | geplant | Kein Treiber im Worker. |
| PlutoSDR | geplant | Kein Treiber im Worker. |
| USRP | geplant | Kein Treiber im Worker. |
| DSP Test Source | umgesetzt | Synthetisches Signal, ohne Hardware. |
| Remote: IP:Port | teilweise | Im Dialog vorhanden. Der Betrieb über das Netz ist nicht als eigener Test beschrieben. |

## Suche, Bänder und Sweep

| Funktion | Status | Anmerkung |
|---|---|---|
| Bandauswahl per Knopf | umgesetzt | Kurzwahl-Knöpfe (HAM 160 m bis 70 cm) und Band-Browser im Tools-Menü. |
| Frequenz-Scanner | teilweise | Vorhanden im Tools-Menü. Ob er den gesamten Frequenzbereich am Stück absucht, ist noch nicht gesondert geprüft. |
| Automatische Klassifizierung der Frequenzen nach Band (Machine Learning) | geplant | Nicht umgesetzt. Die Zuordnung zu Bändern erfolgt über die Bandtabellen. |

## Analoge und Hörfunk-Modi

| Funktion | Status | Anmerkung |
|---|---|---|
| NFM / AM / SSB / CW | umgesetzt | Über den Demodulator-Menüs des Empfängers. |
| DAB+ | umgesetzt | Eigenes DAB-Fenster (siehe [decoder.md](decoder.md)). |
| FM mit RDS | geplant | Der analoge FM-Empfang ist da, eine RDS-Dekodierung wurde im Programm nicht gefunden. |
| DRM | teilweise | Der Modus ist in der Oberfläche eingetragen. Die Dekodierung im Worker wurde nicht gefunden, der Stand muss noch geprüft werden. |
| DVB-T / DVB-T2 / DVB-C / DVB-S2 | geplant | Kein Decoder im Programm. |

## Digitale Modi

| Funktion | Status | Anmerkung |
|---|---|---|
| DMR | umgesetzt | Siehe [decoder.md](decoder.md#dmr--digital-mobile-radio-weltweite-frequenzliste). |
| P25 | teilweise | Fenster und Anzeige vorhanden. Die Audio-Dekodierung läuft über eine externe Komponente (dsd-fme). |
| TETRA | umgesetzt | Siehe [decoder.md](decoder.md#tetra--digitalisierte-bündelfunknetze). |
| D-STAR, M17, NXDN, YSF | umgesetzt | Siehe [decoder.md](decoder.md). |
| FT8 | umgesetzt | Im Worker vorhanden. |
| Pager | umgesetzt | Eigenes Fenster (Screenshot in den Galerie-Bildern der README). |
| RTTY, CW, PSK31, SSTV | umgesetzt | Siehe [decoder.md](decoder.md). |

## Flug, Schiff und Wetter

| Funktion | Status | Anmerkung |
|---|---|---|
| ADS-B (1090 MHz) | umgesetzt | Flugzeugliste und Karte. Siehe [decoder.md](decoder.md#ads-b--flugzeug-positionen-1090-mhz). |
| ACARS | umgesetzt | Eigenes Fenster mit Sync-, Lock-, CRC- und Parität-Anzeige. |
| VDL2, HFDL, UAT 978 | teilweise | Eigene Fenster und Menüeinträge sind da. Die Dekodierung je Modus ist noch nicht überall geprüft. |
| AIS (Schiffe) | umgesetzt | Schiffsliste im Fenster. Siehe [decoder.md](decoder.md#ais--automatic-identification-system-schiffe). |
| Wetterzentrale: Warnungen, Radar, Blitze | umgesetzt | DWD-Warnungen, Radar und Blitzdaten. Siehe [wetter.md](wetter.md). |
| Wetter-Karten 2D und 3D | umgesetzt | 3D über Cesium. |
| Wettersatelliten-Bilder (APT / LRPT) | geplant | Die Satellitenbahnen sind umgesetzt, ein Bilddecoder für Wettersatelliten noch nicht. |
| HF-Fax (Wetterkarten) | umgesetzt | Siehe [wetter.md](wetter.md#hf-fax--sendezeiten--utc-vs-mez). |
| Radiosonden | umgesetzt | Eigenes Fenster. |

## 3D-Ansichten

| Funktion | Status | Anmerkung |
|---|---|---|
| Satelliten-Bahn in 3D | umgesetzt | Siehe [add-channel.md](add-channel.md). |
| Sky / Weltall in 3D | umgesetzt | Siehe [add-channel.md](add-channel.md). |
| Wetter-Karte in 3D | umgesetzt | Siehe [wetter.md](wetter.md#wz-karten-2d--3d). |

## Geplant

Der Abschnitt listet, was noch nicht da ist. Die Reihenfolge sagt nichts über den
Zeitplan.

1. Weitere Empfangsgeräte: HackRF, SDRplay, BladeRF, LimeSDR, PlutoSDR, USRP
2. Airspy R2 im Betrieb: eigener Worker, Auswahl im Dialog, Test mit Hardware
3. Automatische Klassifizierung der Frequenzen nach Band
4. DVB-T / T2 / C / S2
5. FM-RDS
6. Wettersatelliten-Bilder (APT, LRPT)
7. DRM vollständig prüfen und ggf. umsetzen
