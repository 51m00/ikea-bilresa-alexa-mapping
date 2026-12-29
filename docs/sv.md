# IKEA BILRESA – Knappmappning för Amazon Alexa

[English / README](../README.md)

Den 29 december 2026 testades en IKEA BILRESA-fjärrkontroll med rullhjul, parkopplad med Alexa via Matter. Alexa visade tio numrerade fjärrkontrollposter; nio identifierades genom fysiska tester.

| Vald grupp (LED) | Tryck i mitten | Medurs (upp) | Moturs (ned) |
| --- | ---: | ---: | ---: |
| 1 | 7 | 5 | 6 |
| 2 | 9 | 1 | 4 |
| 3 | 3 | 10 | 2 |

Numren avser ordningstalen i Alexas namn, inte Matter-endpunkternas ID. Ingen funktion identifierades för den åttonde posten. Ta inte bort den baserat på den här guiden.

## Konfigurera Alexa-rutiner

Parkoppla fjärrkontrollen via Matter enligt IKEA:s instruktioner. Välj en grupp och kontrollera lysdioden. Öppna Mer → Rutiner → + i Alexa-appen och välj motsvarande numrerad smart hem-enhet som utlösare. Välj en knapphändelse med enkelt tryck om det finns. Använd tillfälligt en ofarlig åtgärd, till exempel att Alexa säger numret. Tryck en gång i mitten eller vrid hjulet exakt ett steg. Vänta och upprepa för att bekräfta. Byt namn på posterna och tilldela sedan önskad åtgärd.

Bekräftat exempel i den italienska Alexa-appen: 3:e fjärrkontrollen → ”Pulsante Sinistra” (vänster knapp) → ”Pressione singola” (enkelt tryck), motsvarande mittenknappen i grupp 3. Exakta undermenynamn för övriga åtta poster noterades inte. Långtryck, dubbeltryck och steglös dimning testades inte.

Endast en fjärrkontroll och en Alexa-konfiguration testades. Ordningen kan variera beroende på installation, ny parkoppling, firmware eller appversion (ej noterade). Verifiera din egen mappning. Oberoende projekt utan koppling till IKEA eller Amazon. Rapportera skillnader i issues utan parkopplingskoder, serienummer eller personuppgifter.

[GitHub Issues](https://github.com/51m00/ikea-bilresa-alexa-mapping/issues) · [IKEA manual](https://www.ikea.com/it/it/manuals/bilresa-telecomando-bianco-smart-rotella-di-scorrimento__AA-2668729-2-2.pdf) · [Amazon Alexa routines](https://digprjsurvey.amazon.com/csad/help/node/G2PYLKJN3XVZ55EQ)
