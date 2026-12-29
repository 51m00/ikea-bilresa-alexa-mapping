# IKEA BILRESA – Mappatura per Amazon Alexa

[English / README](../README.md)

Il 29 dicembre 2026 è stato provato un telecomando IKEA BILRESA con rotella, associato ad Alexa tramite Matter. Alexa mostrava dieci controlli remoti numerati; nove sono stati identificati con prove fisiche.

| Gruppo selezionato (LED) | Pressione centrale | Senso orario (su) | Senso antiorario (giù) |
| --- | ---: | ---: | ---: |
| 1 | 7 | 5 | 6 |
| 2 | 9 | 1 | 4 |
| 3 | 3 | 10 | 2 |

I numeri si riferiscono ai nomi ordinali assegnati da Alexa, non agli ID degli endpoint Matter. L'ottavo controllo remoto non ha una funzione identificata: non eliminarlo sulla base di questa guida.

## Configurazione delle routine

Associa il telecomando ad Alexa tramite Matter seguendo le istruzioni IKEA. Seleziona un gruppo e controlla il LED. Nell'app Alexa apri Altro → Routine → +; come evento scegli il dispositivo smart home numerato. Se disponibile, seleziona un evento pulsante con pressione singola. Usa temporaneamente un'azione innocua, ad esempio far pronunciare ad Alexa il numero. Premi il centro una volta oppure ruota la rotella di un solo scatto, attendi e ripeti per confermare. Rinomina i controlli, poi assegna l'azione desiderata.

Esempio verificato: 3º controllo remoto → Pulsante Sinistra → Pressione singola, corrispondente al centro del gruppo 3. Le etichette degli altri otto sottomenu non sono state annotate; pressione lunga, doppia e regolazione continua non sono state verificate.

Un solo esemplare e una configurazione Alexa: l'ordine potrebbe cambiare con installazioni, nuove associazioni, firmware e versioni dell'app (non annotati). Verifica la tua mappa prima di usarla. Progetto indipendente, non ufficiale IKEA o Amazon. Segnala eventuali differenze nelle issue senza codici di associazione, numeri di serie o dati personali.

[GitHub Issues](https://github.com/51m00/ikea-bilresa-alexa-mapping/issues) · [IKEA manual](https://www.ikea.com/it/it/manuals/bilresa-telecomando-bianco-smart-rotella-di-scorrimento__AA-2668729-2-2.pdf) · [Amazon Alexa routines](https://digprjsurvey.amazon.com/csad/help/node/G2PYLKJN3XVZ55EQ)
