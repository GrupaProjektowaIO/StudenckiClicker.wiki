Docelowa platforma: PC

Język programowania: Python

Kompilator: PyCharm

Biblioteki dodatkowe: PyGame

Bazy danych: Firebase

Skład Grupy: Jakub Pawelec, Mateusz Papis, Łukasz Bieniecki, Jakub Krawczyk

Temat Projektu: Clicker o tematyce studenckiej

**Początek rozgrywki (pre-game):**

- początek rozgrywki w formie okien dialgowych z animacjami (animacja z "wyrzucaniem" gracza od budynku do budynku)
- wybór początkowych bonusów jako wybór "matury"
- wybór poziomu trudności jako wybór kierunku studiów
- po wyborach następuje właściwa rozgrywka

**Główna oś rozgrywki (clicker):**

- gracz posiada trzy paski statystyk: Zdrowie fizyczne, Zdrowie psychiczne, Czas
- każda ze statystyk zaczyna pełna i z czasem spada 
- na główym ekranie pojawiają się "cele" w postaci grafik ze wkomponowanym miernikiem o różnej długości
- celem jest wypełnianie mierników poprzez klikanie na nie, sukces odzyskuje stracone statystyki
- koniec aktualnej rozgrywki następuje gdy chociaż jedna statystyka spada do zera
- po przetrwaniu studiów przez określony okres czasu (ustalony przez wybór kierunku), gracz wygrywa i otrzymuje permanentny bonus do jednej z głównych statystyk, które aplikuje się do następnych rozgrywek (jedna ze statystyk spada wolniej)
- po pokonaniu wszystkich trzech poziomów trudności odblokowuje się "tryb nieskończony", gdzie nie ma ograniczenia czasowego i celem gracza jest przetrwanie jak najdłużej

**System drugorzędnej progresji:**

- osiągnięcia odblokowujące unikalne bonusy (na daną sesję rozgrywki)
- osiągnięcia odblokowuje się przez wypełnienie odpowiedniej ilości lub kombinacji celów
- każde odblokowanie osiągnięcia dopisuje je do spisu w głównym menu
- _w zależności od dalszych czynników:_ osiągnięcia mogą odblokować kosmetyczne przedmioty do personalizacji awatara gracza

**Tryb "sesji":**

- po odpowiednim czasie zaczyna się osobny tryb rozgrywki "sesja"
- podczas sesji trzy główne statystyki są "zamrożone", jedynym celem gracza jest wypełnienie nowego miernika poprzez zaliczanie egzaminów (celów unikalnych dla tego trybu)
- podczas trybu sesji pojawiają się specjalne cele wypełniane jednym kliknięciem które ułatwiają rozgrywkę w tym trybie
- aby "zaliczyć" tryb sesji, należy wypełnić ten nowy miernik, dopuszczalny jest margines błędu ale im większy ubytek tym trudniejsza będzie następna "sesja"
- po sesji następuje powrót do normalnej rozgrywki, ale zaraz po sesji gracz otrzymuje okazję do uzupełnienia głównych statystyk poprzez proste cele

**Kierunki:**

- STUDIA PODYPLOMOWE: łatwy poziom, nagroda: czas
- INFORMATYKA: średni poziom, nagroda: zdrowie psychiczne
- MEDYCZNY: najtrudniejszy kierunek, nagroda: zdrowie fizyczne

**poziom trudności:**

- łatwy - 3 lata,
- średni - 5 lat,
- trudny - 6 lat,

Główny ekran rozgrywki clickera jako zapętlona animacja, najprawdopodobniej pixel-art. Tryb sesji zmienia kolor ekranu na odcienie czerwieni.

**Zastosowanie bazy danych:**

- zapisywanie postępów gracza (zaliczeń "kierunków", odkryte osiągnięcia, odblokowane przedmioty kosmetyczne, personalny rekord trybu nieskończonego)
- globalny ranking graczy na podstawie najdłuższego czasu z trybu nieskończonego
- autoryzacja na podstawie kont obsługiwanych przez Firebase