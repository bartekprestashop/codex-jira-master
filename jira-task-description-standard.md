# Standard opisu zadan Jira

Ten standard sluzy do wstepnej oceny i porzadkowania opisow zadan w projektach Jira.

## Kiedy opis jest wystarczajacy

Opis zadania mozna uporzadkowac, jezeli zawiera przynajmniej:

- cel biznesowy lub uzytkowy zadania,
- zakres zmiany albo problem do rozwiazania,
- oczekiwane zachowanie po wdrozeniu,
- kontekst techniczny lub projektowy, jezeli jest istotny,
- materialy pomocnicze, np. Figma, copy, regulamin, linki,
- informacje potrzebne do testow.

Jezeli opis nie pozwala jasno odpowiedziec, co ma zostac zmienione, gdzie, po co i jak sprawdzic rezultat, nalezy dodac komentarz z prosba o doprecyzowanie.

Wyjatek: jezeli autorem albo reporterem zadania jest `Bartek hub.Tech`, nie dodajemy komentarza z prosba o doprecyzowanie, zeby nie tworzyc sytuacji, w ktorej autor pisze sam do siebie. W takim przypadku mozna nadal uporzadkowac i rozbudowac opis zadania, jezeli dostepna tresc pozwala sensownie przygotowac strukture.

## Eskalacja priorytetu

Jezeli zadanie dotyczy problematycznego albo krytycznego obszaru zakupowego, automatyzacja powinna podniesc priorytet z `Medium` na wyzszy poziom.

Obszary traktowane jako krytyczne:

- koszyk,
- dodawanie do koszyka,
- checkout / skladanie zamowienia,
- platnosci,
- dostawy,
- naliczanie cen, rabatow albo promocji,
- podsumowanie zamowienia,
- logowanie lub rejestracja, jezeli blokuje zakup.

Domyslna akcja: jezeli aktualny priorytet to `Medium`, zmien go na `High`. Jezeli priorytet jest juz `High` albo wyzszy, nie obnizaj go i nie zmieniaj bez potrzeby.

Do notatki diagnostycznej warto dopisac, ktory obszar spowodowal eskalacje, np. `Eskalacja: koszyk / performance koszyka`.

## Proponowana struktura opisu

### Projekt i materialy

- Projekt:
- Copy:
- Dodatkowe materialy:
- Uwagi od zespolu:

### Info do wdrozenia

- Modul / obszar:
- SQL / migracje:
- Sciezki techniczne:
- Zaleznosci:

### Opis dla programisty

#### Cel

Krotki opis, co ma zostac wdrozone i jaki problem rozwiazuje zmiana.

#### Zakres prac

- elementy UI lub logiki do wdrozenia,
- obsluga wariantow desktop / mobile,
- integracje lub dane dynamiczne,
- stany hover, focus, empty, loading, error, jezeli dotyczy,
- wymagania dostepnosci, np. focusy, aria-labels.

#### Uwagi techniczne

- zgodnosc z aktualnym stackiem,
- niezaleznosc i reuzywalnosc modulu,
- zgodnosc z istniejacym stylingiem,
- wymagania wydajnosciowe lub responsywnosc.

### Opis dla testera

#### Co przetestowac

- glowne scenariusze uzytkownika,
- warianty danych,
- przypadki brzegowe,
- zachowanie na desktop i mobile,
- zgodnosc z projektem graficznym i copy.

#### Srodowiska i urzadzenia

- Chrome desktop,
- Safari iOS,
- Chrome Android,
- responsive od 320px+,
- inne przegladarki lub urzadzenia, jezeli wymagane.

#### Kryteria akceptacji

- uzytkownik widzi oczekiwany efekt,
- funkcjonalnosc dziala zgodnie z zalozeniami,
- nie ma regresji w powiazanych obszarach,
- widok jest zgodny z projektem i responsywny,
- testy obejmuja wskazane przegladarki i urzadzenia.

## Przykladowy komentarz, gdy opis jest zbyt ogolny

Komentarze automatyzacji powinny brzmiec naturalnie i pomocnie, jak normalna wiadomosc od osoby z zespolu. Unikamy sztywnego, formularzowego tonu i nie wklejamy zbyt dlugiej listy pytan, jezeli wystarcza 2-4 konkretne punkty.

Przyklad:

Czesc, potrzebuje jeszcze kilku szczegolow, zeby dobrze ulozyc to zadanie dla programisty i testera. Doprecyzuj prosze w komentarzu:

- jaki konkretnie obszar lub scenariusz ma zostac sprawdzony albo zmieniony,
- jakie jest oczekiwane zachowanie,
- jakie sa obecne problemy lub ryzyka,
- czy sa linki do projektu, copy, regulaminu albo innych materialow,
- na jakich urzadzeniach i przegladarkach trzeba to zweryfikowac.

Odpowiedz prosze w komentarzu pod tym zadaniem. Na podstawie odpowiedzi uzupelnie opis i przepisze go do standardowej struktury: materialy, info do wdrozenia, opis dla programisty, opis dla testera i kryteria akceptacji.

## Obsluga komentarzy

Jezeli automatyzacja prosi o doprecyzowanie, powinna zawsze prosic o odpowiedz w komentarzu, a nie o reczna edycje opisu.

Powod:

- komentarz zostaje jako slad decyzji i kontekstu,
- automatyzacja moze pozniej pobrac nowy komentarz,
- na podstawie komentarza moze samodzielnie poprawic opis zgłoszenia,
- zmniejszamy ryzyko, ze automatyzacja zapomni pierwotny kontekst albo poprawi opis bez uwzglednienia odpowiedzi.

Jezeli ktos doda komentarz z dodatkowymi informacjami:

1. Pobierz aktualny opis zadania.
2. Pobierz nowe komentarze od ostatniego przetworzenia.
3. Odrzuc komentarze dodane przez automatyzacje, jezeli sa tylko prosba o doprecyzowanie.
4. Polacz tresc opisu z nowymi informacjami z komentarzy.
5. Zaktualizuj opis zadania w standardowej strukturze.
6. Zapisz w pamieci, ktore komentarze zostaly wykorzystane.

Jezeli uzytkownik poprawi opis bez komentarza, automatyzacja tez moze dzialac, ale preferowana sciezka po prosbie o doprecyzowanie to odpowiedz w komentarzu.

## Komentarze motywujace przy gotowosci na produkcje

Automatyzacja moze dodac krotki, naturalny komentarz motywujacy, jezeli zadanie przejdzie do statusu oznaczajacego gotowosc na produkcje, np. `Gotowe na prod`, `Gotowe na PROD`, `Ready for prod`, `Ready for production`, `Do wdrozenia na prod` albo `Do wdrożenia na prod`.

Zasady:

- komentarz dodajemy tylko raz dla jednego zadania,
- komentarz ma brzmiec naturalnie, jak krotka wiadomosc od osoby z zespolu,
- nie uzywamy za kazdym razem tego samego tekstu,
- wybieramy losowo albo rotacyjnie jeden wariant z puli zapisanej w `jira-task-automation-state.json`,
- nie dodajemy komentarza, jezeli reporterem albo autorem zadania jest `Bartek hub.Tech`,
- nie dodajemy komentarza, jezeli ostatni podobny komentarz zostal juz dodany przez automatyzacje.

Przyklady dopuszczalnego tonu:

- Super, fajnie dopiete. Dzieki za sprawne domkniecie tematu.
- Bardzo dobrze to wyglada, dzieki za doprowadzenie zadania do konca.
- Elegancko, zadanie wyglada na dopiete i gotowe do kolejnego kroku.
- Dobra robota, wyglada to klarownie i gotowo na prod.
- Dzieki, fajnie doprowadzone do finalu.

W pamieci zadania warto zapisac:

- `motivationalCommentAction` - np. `added`, `skipped_internal_account`, `skipped_already_added`, `not_applicable`,
- `motivationalCommentId` - ID komentarza dodanego przez automatyzacje,
- `lastSeenStatusName` - ostatni znany status zadania,
- `lastMotivationalCommentAt` - czas dodania komentarza.

## Pamiec automatyzacji

Automatyzacja powinna utrzymywac lokalny stan przetwarzania zadan w pliku `jira-task-automation-state.json`.

Automatyzacja nie analizuje zadan starszych niz ustalone progi:

- `ONLY-470` dla projektu `ONLY`,
- `SEOO-7` dla projektu `SEOO` / SEO,
- `STAR-166` dla projektu `STAR` / STARS.

Oznacza to, ze pomijamy klucze z numerem nizszym niz prog danego projektu, nawet jezeli zostaly ostatnio zaktualizowane albo maja nowe komentarze.

## Harmonogram monitorowania

Monitorowanie Jiry powinno dzialac w godzinach 7:00-16:00 czasu Europe/Warsaw, co 5 minut.

Poza tym zakresem automatyzacja nie powinna dodawac komentarzy, edytowac opisow ani zmieniac priorytetow.

Dla kazdego zadania zapisujemy:

- `issueKey` - klucz zadania, np. `ONLY-470`,
- `projectKey` - projekt Jira,
- `summary` - tytul zadania z ostatniego sprawdzenia,
- `reporterDisplayName` i `creatorDisplayName` - do reguly pomijania komentarzy dla `Bartek hub.Tech`,
- `lastSeenUpdated` - data ostatniej zmiany zadania w Jirze,
- `lastProcessedAt` - kiedy automatyzacja ostatnio analizowala zadanie,
- `lastSeenCommentIds` - komentarze widziane przez automatyzacje,
- `usedCommentIds` - komentarze, ktore zostaly wykorzystane do aktualizacji opisu,
- `descriptionState` - aktualna ocena opisu:
  - `missing` - brak opisu,
  - `too_general` - opis zbyt ogolny,
  - `ready_to_structure` - opis wystarczajacy do uporzadkowania,
  - `structured` - opis zostal uporzadkowany,
- `lastAction` - ostatnia wykonana akcja:
  - `none`,
  - `comment_requested_details`,
  - `comment_skipped_internal_account`,
  - `description_structured`,
  - `description_updated_from_comment`,
- `commentIds` - lista komentarzy dodanych przez automatyzacje,
- `descriptionVersionTag` - znacznik wersji struktury, np. `onlybio-description-v1`,
- `priorityAction` - informacja, czy priorytet zostal podniesiony albo zostal bez zmian,
- `motivationalCommentAction` - informacja, czy dodano albo pominieto komentarz motywujacy,
- `motivationalCommentId` - ID komentarza motywujacego dodanego przez automatyzacje,
- `lastSeenStatusName` - ostatni znany status zadania,
- `lastMotivationalCommentAt` - kiedy dodano komentarz motywujacy,
- `notes` - krotka notatka diagnostyczna.

Logika cykliczna:

1. Pobierz zadania z wybranych projektow.
2. Pomin zadania starsze niz ustalone progi, np. `ONLY-470`, `SEOO-7` i `STAR-166`.
3. Dla kazdego zadania pobierz aktualny opis, date aktualizacji i komentarze.
4. Pomin zadanie, jezeli `lastSeenUpdated` nie zmienilo sie od ostatniego przetworzenia, nie ma nowych komentarzy i `descriptionState` to `structured`.
5. Jezeli sa nowe komentarze z dodatkowymi informacjami, uzyj ich do aktualizacji opisu zadania.
6. Jezeli opis jest pusty albo zbyt ogolny:
   - dodaj komentarz z prosba o doprecyzowanie,
   - popros o odpowiedz w komentarzu pod zadaniem,
   - ale nie dodawaj komentarza, jezeli reporterem albo autorem jest `Bartek hub.Tech`,
   - zapisz stan jako `missing` albo `too_general`.
7. Jezeli opis jest wystarczajacy:
   - przebuduj opis do standardowej struktury,
   - zapisz stan jako `structured`,
   - zapisz `descriptionVersionTag`.
8. Jezeli tresc zadania dotyczy krytycznego obszaru zakupowego i priorytet to `Medium`, podnies priorytet na `High`.
9. Jezeli zadanie przeszlo do statusu gotowosci na produkcje i nie jest zadaniem konta `Bartek hub.Tech`, dodaj jeden naturalny komentarz motywujacy z puli wariantow.
10. Przy kolejnych przebiegach sprawdzaj tylko zadania nowe, zmienione od ostatniego przetworzenia albo takie, ktore maja nowe komentarze.
