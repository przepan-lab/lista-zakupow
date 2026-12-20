# Zasady pracy nad aplikacją „Lista zakupów”

Instrukcje dotyczą całego repozytorium.

## Zakres zmian i zgoda właściciela

- Komunikuj się z właścicielem prostym językiem po polsku. Opisuj skutki zmian dla osoby korzystającej z telefonu, wykryte problemy, ryzyka i ograniczenia testów.
- Zachowuj istniejący wygląd, polski interfejs i sposób działania. Zmiany wprowadzaj wyłącznie na wyraźną prośbę właściciela. Zauważone przy okazji problemy przedstaw jako propozycje.
- Pracuj na osobnej gałęzi. Przedstaw właścicielowi różnice i wyniki testów. Publikacja lub scalenie zmian w głównej gałęzi wymaga jego wyraźnego zatwierdzenia. Dotyczy to również dokumentacji.

## Zachowanie listy i obsługa dotyku

- Zachowaj szybkie dodawanie przyciskiem „+” i klawiszem Enter, podpowiedzi w trakcie wpisywania oraz dopasowanie drobnych literówek. Wybór kupionego towaru przywraca go do zakupów. Istniejący towar może zajmować tylko jedno miejsce w obu sekcjach łącznie.
- Zachowaj polską kolejność alfabetyczną osobno w „Do kupienia” i „Kupione”. Zaznaczenie pola przenosi towar na dół, wyszarza go i przekreśla. Odznaczenie przywraca go do zakupów.
- Zachowaj zmianę nazwy, blokadę duplikatów także przy edycji oraz trwałe usuwanie z potwierdzeniem. Usunięty towar znika również z podpowiedzi.
- W wierszu tylko pole wyboru przełącza status towaru. Krótkie dotknięcie nazwy pozostawia towar w bieżącej sekcji. Zachowaj długie przytrzymanie do edycji. Obecnie po 500 ms wiersz się podświetla, a po zwolnieniu palca otwiera się edytor. Ruch większy niż 10 pikseli CSS, opuszczenie obszaru pola i nazwy lub anulowanie gestu przerywa przytrzymanie. Przewijanie nie może zmieniać statusu ani otwierać edytora.
- Zachowaj kompaktowy układ, oba motywy systemowe i ikonę białego koszyka na zielonym tle. Ustalona wysokość zwykłego wiersza to 42 px. Obecny układ dopuszcza wzrost przy zawijaniu tekstu. Nie zmieniaj tych wymiarów ani nie dodawaj zbędnych przycisków lub komunikatów.

## Dane i zgodność

- Dane użytkownika pozostają lokalnie. Do pracy i testów używaj fikcyjnych nazw. Nie umieszczaj rzeczywistych list, eksportów ani zrzutów z danymi w repozytorium, zgłoszeniach lub materiałach do przeglądu.
- Zachowaj możliwość odczytu istniejącego zapisu pod kluczem `lista-zakupow-pl-v1` i kopii JSON w wersji 1. Zapis lokalny to tablica wpisów z polami `name` i `done`. Plik kopii zawiera tę tablicę w polu `items` oraz liczbowe pole `version`.
- Aktualizacja aplikacji musi zachować towary i ich statusy. Jeżeli zmiana wymaga migracji, sprawdź ją na fikcyjnej liście w starym formacie i obsłuż błąd bez utraty oryginału. Nie zalecaj czyszczenia danych witryny jako sposobu aktualizowania aplikacji.
- Przy imporcie sprawdzaj całą kopię przed zastąpieniem listy i zachowaj potwierdzenie użytkownika. Anulowanie lub odrzucenie pliku musi zachować dotychczasowe dane.

## Wydania i weryfikacja

- Szczegółowe raporty z testów, propozycje poprawek i informacje o urządzeniu właściciela zapisuj w prywatnych notatkach poza repozytorium. W publicznej dokumentacji zachowuj instrukcje i krótkie ostrzeżenia przydatne użytkownikom.

- Uwzględniaj instalację pod ścieżką `/lista-zakupow/`. Zachowaj działające ścieżki względne, zakres i tożsamość zainstalowanej PWA.
- Przy każdej aktualizacji aplikacji zwiększ numer wersji w stopce `index.html`. Tego samego oznaczenia (np. `v1.1`) użyj jako końcówki nazwy pamięci `CACHE` w `sw.js`. Sprawdź komplet plików potrzebnych offline. Zachowaj usuwanie tylko starych pamięci z prefiksem aplikacji. Sama edycja dokumentacji nie wymaga zmiany wersji.
- Dobierz testy do zmiany. Przy zmianach w liście sprawdź oba statusy, polską kolejność, literówki, duplikaty oraz zapis po ponownym otwarciu. Przy zmianach dotyczących danych sprawdź też eksport, import starej kopii, odrzucenie błędnego pliku i anulowanie importu.
- Przy zmianach interfejsu sprawdź zwykły dotyk, przytrzymanie, przewijanie, oba motywy i wysokość wiersza. Uwzględnij aplikację uruchamianą z ekranu głównego telefonu z Androidem. Jeżeli użyto emulacji, wskaż, które próby wymagają jeszcze telefonu.
- Przy wydaniu aplikacji sprawdź start bez sieci po pierwszym otwarciu online oraz przejście ze starej wersji na nową z zachowaniem listy.
