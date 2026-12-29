# IKEA BILRESA – Knopindeling voor Amazon Alexa

[English / README](../README.md)

Op 29 december 2026 is één IKEA BILRESA-afstandsbediening met scrollwiel getest, via Matter gekoppeld aan Alexa. Alexa toonde tien genummerde afstandsbedieningen; negen zijn door fysieke tests geïdentificeerd.

| Geselecteerde groep (LED) | Middelste knop | Met de klok mee (omhoog) | Tegen de klok in (omlaag) |
| --- | ---: | ---: | ---: |
| 1 | 7 | 5 | 6 |
| 2 | 9 | 1 | 4 |
| 3 | 3 | 10 | 2 |

De nummers verwijzen naar de rangtelwoorden van Alexa, niet naar de Matter-endpoint-ID's. Voor de achtste vermelding is geen functie vastgesteld. Verwijder deze niet op basis van deze handleiding.

## Alexa-routines instellen

Koppel de afstandsbediening via Matter volgens de IKEA-handleiding. Selecteer een groep en controleer de LED. Open in Alexa Meer → Routines → + en kies het bijbehorende genummerde smarthome-apparaat als trigger. Kies indien mogelijk een knopgebeurtenis met één druk. Gebruik tijdelijk een onschuldige actie, bijvoorbeeld Alexa het nummer laten uitspreken. Druk eenmaal in het midden of draai het wiel precies één klik. Wacht en herhaal ter bevestiging. Geef de vermeldingen herkenbare namen en wijs daarna de gewenste actie toe.

Bevestigd voorbeeld in de Italiaanse Alexa-app: 3e afstandsbediening → ‘Pulsante Sinistra’ (linkerknop) → ‘Pressione singola’ (enkele druk), voor de middelste knop van groep 3. De exacte submenu-labels van de overige acht vermeldingen zijn niet vastgelegd. Lang indrukken, dubbel indrukken en continu dimmen zijn niet getest.

Slechts één afstandsbediening en Alexa-configuratie zijn getest. De volgorde kan verschillen per installatie, herkoppeling, firmware of appversie (niet vastgelegd). Controleer je eigen indeling. Onafhankelijk project, niet verbonden aan IKEA of Amazon. Meld afwijkingen via issues zonder koppelcodes, serienummers of persoonsgegevens.

[GitHub Issues](https://github.com/51m00/ikea-bilresa-alexa-mapping/issues) · [IKEA manual](https://www.ikea.com/it/it/manuals/bilresa-telecomando-bianco-smart-rotella-di-scorrimento__AA-2668729-2-2.pdf) · [Amazon Alexa routines](https://digprjsurvey.amazon.com/csad/help/node/G2PYLKJN3XVZ55EQ)
