# IKEA BILRESA – Mapowanie przycisków dla Amazon Alexa

[English / README](../README.md)

29 grudnia 2026 r. przetestowano jeden pilot IKEA BILRESA z pokrętłem, sparowany z Alexą przez Matter. Alexa wyświetlała dziesięć ponumerowanych pozycji pilota; dziewięć zidentyfikowano w testach fizycznych.

| Wybrana grupa (LED) | Naciśnięcie środka | Zgodnie z ruchem wskazówek zegara (w górę) | Przeciwnie do ruchu wskazówek zegara (w dół) |
| --- | ---: | ---: | ---: |
| 1 | 7 | 5 | 6 |
| 2 | 9 | 1 | 4 |
| 3 | 3 | 10 | 2 |

Numery oznaczają nazwy porządkowe nadane przez Alexę, a nie identyfikatory punktów końcowych Matter. Nie zidentyfikowano funkcji ósmej pozycji. Nie usuwaj jej na podstawie tego poradnika.

## Konfigurowanie rutyn Alexa

Sparuj pilot przez Matter zgodnie z instrukcją IKEA. Wybierz grupę i sprawdź diodę LED. W aplikacji Alexa otwórz Więcej → Rutyny → + i wybierz odpowiednią ponumerowaną pozycję inteligentnego domu jako wyzwalacz. Jeśli jest dostępne, wybierz zdarzenie pojedynczego naciśnięcia przycisku. Tymczasowo ustaw nieszkodliwą akcję, np. wypowiedzenie numeru przez Alexę. Naciśnij środek raz lub obróć pokrętło dokładnie o jeden krok. Poczekaj i powtórz próbę. Zmień nazwy pozycji i przypisz właściwe działanie.

Potwierdzony przykład z włoskiej aplikacji: 3. pilot → „Pulsante Sinistra” (lewy przycisk) → „Pressione singola” (pojedyncze naciśnięcie), odpowiadający środkowi grupy 3. Nie zanotowano dokładnych etykiet podmenu pozostałych ośmiu pozycji. Nie sprawdzono długich i podwójnych naciśnięć ani płynnego ściemniania.

Test dotyczy jednego pilota i jednej konfiguracji Alexa. Kolejność może się różnić zależnie od instalacji, ponownego parowania, firmware'u lub wersji aplikacji (nie zanotowano). Sprawdź własne mapowanie. Niezależny projekt, niepowiązany z IKEA ani Amazonem. Zgłaszaj różnice w issues bez kodów parowania, numerów seryjnych i danych osobowych.

[GitHub Issues](https://github.com/51m00/ikea-bilresa-alexa-mapping/issues) · [IKEA manual](https://www.ikea.com/it/it/manuals/bilresa-telecomando-bianco-smart-rotella-di-scorrimento__AA-2668729-2-2.pdf) · [Amazon Alexa routines](https://digprjsurvey.amazon.com/csad/help/node/G2PYLKJN3XVZ55EQ)
