# Lista zakupów

Lista zakupów na telefon, z obsługą bez internetu po pierwszym otwarciu online i pobraniu plików. Aby mieć ją pod ręką, wybierz w menu przeglądarki opcję instalacji lub dodania do ekranu głównego.

**[Otwórz Listę zakupów](https://przepan-lab.github.io/lista-zakupow/)**

## Korzystanie na telefonie

- Wpisz nazwę i dotknij „+” lub naciśnij Enter. Możesz też wybrać towar z podpowiedzi. Wybranie kupionego towaru przywraca go do zakupów.
- Dotknij pola wyboru obok nazwy, aby przenieść towar do sekcji „Kupione”. Kolejne dotknięcie pola przywraca go do „Do kupienia”. Obie sekcje są sortowane alfabetycznie.
- Aby zmienić nazwę lub usunąć towar, przytrzymaj go przez około pół sekundy i podnieś palec. Możesz również użyć przycisku „Edytuj”.

## Zapis i kopie zapasowe

Lista zapisuje się na urządzeniu, w używanej przeglądarce. Wyczyszczenie danych witryny może ją usunąć. Aby zachować kopię lub przenieść zakupy na inny telefon, rozwiń **Kopia zapasowa listy** u dołu ekranu.

- **Zapisz do pliku** pobiera kopię JSON ze wszystkimi towarami, także kupionymi.
- **Wczytaj z pliku** pozwala wybrać kopię. Po potwierdzeniu zastąpi ona całą bieżącą listę. Jeśli chcesz zachować obecną listę, najpierw zapisz ją do pliku.

Jeśli wcześniej zapisana lista jest pusta i widzisz ostrzeżenie o błędzie odczytu, wstrzymaj się z dodawaniem towarów. Nowy wpis może nadpisać poprzedni zapis. Jeśli widzisz swoje towary, ale aplikacja zgłasza błąd zapisu, wybierz **Zapisz do pliku** przed zamknięciem aplikacji.

## Publikacja i aktualizacja

Aplikacja jest publikowana na GitHub Pages po zatwierdzeniu zmian w głównej gałęzi. Aby pobrać nowe wydanie, otwórz aplikację z dostępem do internetu. Jeśli była już otwarta, zamknij ją i otwórz ponownie. Numer wersji znajdziesz na samym dole, pod sekcją kopii zapasowej.

Interfejs i logika listy są w pliku `index.html`. Plik `manifest.webmanifest` opisuje instalację i ikony, a `sw.js` odpowiada za pliki dostępne offline. Przy wydaniu zwiększamy numer w stopce i oznaczenie pamięci podręcznej w `sw.js`. [Zasady rozwoju projektu](AGENTS.md)
