# IKEA BILRESA – Tastenbelegung für Amazon Alexa

[English / README](../README.md)

Am 29. Dezember 2026 wurde eine IKEA BILRESA-Fernbedienung mit Scrollrad getestet, die über Matter mit Alexa gekoppelt war. Alexa zeigte zehn nummerierte Fernbedienungseinträge; neun wurden durch praktische Tests identifiziert.

| Ausgewählte Gruppe (LED) | Mitteltaste | Im Uhrzeigersinn (hoch) | Gegen Uhrzeigersinn (runter) |
| --- | ---: | ---: | ---: |
| 1 | 7 | 5 | 6 |
| 2 | 9 | 1 | 4 |
| 3 | 3 | 10 | 2 |

Die Zahlen bezeichnen die von Alexa vergebenen Ordnungsnummern, nicht die Matter-Endpunkt-IDs. Für den achten Eintrag wurde keine Funktion festgestellt. Lösche ihn nicht aufgrund dieser Anleitung.

## Alexa-Routinen einrichten

Kopple die Fernbedienung gemäß IKEA-Anleitung über Matter. Wähle eine Gruppe und prüfe die LED. Öffne in der Alexa-App Mehr → Routinen → +; wähle den entsprechenden Smart-Home-Eintrag als Auslöser. Wähle, falls verfügbar, ein Tastenereignis mit einfachem Druck. Nutze zunächst eine harmlose Aktion, etwa die Ansage der Nummer. Drücke die Mitte einmal oder drehe das Rad um genau eine Rastung. Warte und wiederhole den Test. Benenne die Einträge zur leichteren Zuordnung um und weise ihnen anschließend die gewünschte Aktion zu.

Bestätigtes Beispiel in der italienischen Alexa-App: 3. Fernbedienung → „Pulsante Sinistra“ (linke Taste) → „Pressione singola“ (einfacher Druck) entspricht der Mitteltaste der Gruppe 3. Die genauen Menübezeichnungen der übrigen acht Einträge wurden nicht notiert. Langer Druck, Doppeldruck und stufenloses Dimmen wurden nicht geprüft.

Nur ein Exemplar und eine Alexa-Konfiguration wurden getestet. Reihenfolge kann je nach Installation, erneuter Kopplung, Firmware oder App-Version (nicht erfasst) abweichen. Überprüfe deine eigene Zuordnung. Unabhängiges Projekt, nicht mit IKEA oder Amazon verbunden. Melde Abweichungen in den Issues ohne Kopplungscodes, Seriennummern oder persönliche Daten.

[GitHub Issues](https://github.com/51m00/ikea-bilresa-alexa-mapping/issues) · [IKEA manual](https://www.ikea.com/it/it/manuals/bilresa-telecomando-bianco-smart-rotella-di-scorrimento__AA-2668729-2-2.pdf) · [Amazon Alexa routines](https://digprjsurvey.amazon.com/csad/help/node/G2PYLKJN3XVZ55EQ)
