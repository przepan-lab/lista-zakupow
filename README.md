# Lista zakupów

Polska lista zakupów na telefon. Wpisz nazwę i dotknij „+”. W sklepie zaznacz kupiony towar, a przy kolejnych zakupach wybierz go z podpowiedzi. Aplikację można dodać do ekranu głównego i używać bez internetu po pierwszym otwarciu online i pobraniu plików.

**[Otwórz Listę zakupów](https://przepan-lab.github.io/lista-zakupow/)**

## Korzystanie na telefonie

- Wpisz nazwę, a następnie dotknij „+” lub naciśnij Enter. Podpowiedzi wyszukują już zapisane nazwy i uwzględniają drobne literówki. Dotknij podpowiedzi, aby użyć istniejącego towaru. Zatwierdzenie dokładnie dopasowanej nazwy kupionego towaru także przywraca go do zakupów.
- Dotknij pola wyboru lub nazwy. Towar trafi do sekcji „Kupione”, zostanie wyszarzony i przekreślony. Kolejne dotknięcie przywróci go do „Do kupienia”. Każda sekcja jest osobno sortowana według polskiego alfabetu.
- Przytrzymaj nazwę przez około pół sekundy. Kiedy wiersz się podświetli, podnieś palec, aby otworzyć edycję. Możesz również dotknąć „Edytuj” i wybrać ołówek przy towarze. Trwałe usunięcie wymaga potwierdzenia i usuwa nazwę również z podpowiedzi.
- Lista dopasowuje się do jasnego lub ciemnego motywu urządzenia. Na Androidzie otwórz stronę w Brave i wybierz w menu przeglądarki opcję instalacji lub dodania do ekranu głównego. Ikoną aplikacji jest biały koszyk na zielonym tle.

## Zapis i kopie zapasowe

Aplikacja zapisuje każdą zmianę w pamięci bieżącej przeglądarki. Dane listy pozostają na urządzeniu. Drugi telefon lub profil przeglądarki ma własną listę. Wyczyszczenie danych witryny może usunąć zapis. Jeżeli aplikacja ostrzega o błędzie zapisu, zachowaj listę do pliku przed zamknięciem strony.

Rozwiń **Kopia zapasowa listy** u dołu ekranu.

- **Zapisz do pliku** pobiera plik `lista-zakupow-RRRR-MM-DD.json` ze wszystkimi towarami, także kupionymi.
- **Wczytaj z pliku** sprawdza kopię i wyświetla liczbę towarów do wczytania. Potwierdzenie zastępuje całą bieżącą listę. Aby zachować obie listy, przed importem wyeksportuj obecną. Anulowanie i odrzucenie błędnej kopii pozostawiają bieżącą listę na miejscu.

Wewnętrzny zapis w `localStorage` pod kluczem `lista-zakupow-pl-v1` to tablica towarów. Plik kopii otacza tę tablicę obiektem z numerem wersji. Poniższy przykład zawiera dwa fikcyjne towary.

```json
{
  "version": 1,
  "items": [
    { "name": "Chleb", "done": false },
    { "name": "Mleko", "done": true }
  ]
}
```

`done: true` oznacza towar kupiony. Import obsługuje wersję liczbową `1`. Wymaga tekstowej nazwy i wartości logicznej `done`. Po uporządkowaniu odstępów nazwa musi być niepusta i mieścić się w limicie 120 jednostek UTF-16 (dla typowych polskich liter odpowiada to 120 znakom). Wykrywanie duplikatów w obu sekcjach pomija wielkość liter, nadmiarowe odstępy i znaki diakrytyczne. Przykładowo „Łosoś” i „losos” to ten sam wpis.

## Pliki projektu

| Plik | Rola |
| --- | --- |
| [index.html](index.html) | Cały interfejs po polsku, style obu motywów i logika listy, w tym zapis, kopie i rejestracja trybu offline. |
| [manifest.webmanifest](manifest.webmanifest) | Nazwa, ikony, adres startowy, zakres i sposób otwierania zainstalowanej aplikacji. |
| [sw.js](sw.js) | Service worker, czyli skrypt przeglądarki, który przygotowuje pliki do pracy offline i zarządza ich wersjami. |
| [icon-192.png](icon-192.png), [icon-512.png](icon-512.png) | Ikony instalacyjne o wymiarach odpowiednio 192 × 192 i 512 × 512 px. |
| [AGENTS.md](AGENTS.md) | Zasady dalszego rozwoju, testów, ochrony danych i zatwierdzania zmian. |
| README.md | Instrukcja obsługi, publikacji i aktualizowania. |

Projekt jest statyczny. Do uruchomienia wystarczy serwer plików. Aby sprawdzić kopię lokalnie pod taką samą ścieżką jak na GitHub Pages, uruchom poniższe polecenie **w katalogu nadrzędnym** folderu `lista-zakupow`, mając zainstalowany Python 3.

```sh
python3 -m http.server 3000 --bind 127.0.0.1
```

Na tym samym komputerze otwórz `http://localhost:3000/lista-zakupow/`. Adres lokalny ma oddzielną pamięć danych. Service worker działa na localhost lub przez HTTPS.

## Publikacja i aktualizacja

1. Przygotuj zmiany na osobnej gałęzi. Pliki aplikacji są w katalogu głównym repozytorium i są gotowe do publikacji bez budowania. Adres startowy, zakres i identyfikator aplikacji w manifeście to `./`, dlatego zachowaj ścieżkę projektu i względne odnośniki.
2. Przy każdym wydaniu aplikacji zwiększ numer w stopce `index.html` i użyj tego samego oznaczenia jako końcówki nazwy pamięci `CACHE` w `sw.js` (np. `v1.1`). Zachowaj prefiks `lista-zakupow-pwa-`. Jeśli zmieni się zestaw potrzebnych plików, zaktualizuj również `FILES`. Sama dokumentacja nie wymaga zmiany `sw.js`.
3. Przetestuj aktualizację na tym samym lokalnym adresie i w tym samym profilu. Otwórz starą wersję, dodaj dwa fikcyjne towary i zaznacz jeden. Udostępnij nową wersję pod tym samym adresem, otwórz ją online i pozwól przeglądarce pobrać nowy service worker. Ponownie otwórz aplikację bez sieci. Sprawdź wersję interfejsu, obie nazwy, ich statusy i możliwość zapisania następnej zmiany.
4. Przedstaw zmiany i wyniki właścicielowi. Po jego wyraźnej zgodzie można scalić zatwierdzoną wersję do głównej gałęzi. Źródło faktycznie wybrane do publikacji sprawdzisz w GitHub w **Settings → Pages**. Przy publikacji z gałęzi układowi tego repozytorium odpowiadają **Deploy from a branch → main → / (root)**. Podczas przeglądu zweryfikowano opublikowane pliki. Dostęp do ustawień Pages wymaga dodatkowych uprawnień.
5. Po wdrożeniu sprawdź publiczny adres i ponowne otwarcie z ikony na telefonie. Aktualizacja wymaga połączenia z internetem. Już otwarte okno może nadal pokazywać wcześniej załadowany interfejs. Ponowne otwarcie lub odświeżenie ładuje stronę ponownie.

Podczas instalacji service worker pobiera jako zestaw stronę, manifest i obie ikony. Gdy komplet jest gotowy, nowa wersja może przejąć otwarte strony. Usuwa stare pamięci podręczne o prefiksie aplikacji. Lista towarów jest przechowywana osobno w `localStorage`.

Przy otwieraniu aplikacji service worker najpierw próbuje pobrać stronę z sieci. W razie braku odpowiedzi lub błędu HTTP sięga po zapisaną stronę. Dla pozostałych plików najpierw sprawdza pamięć podręczną. Samo opublikowanie nowego `index.html` bez aktualizacji `sw.js` może dać nowy interfejs online i stary po odłączeniu sieci.

## Wynik przeglądu wersji 583834b

Wszystkie pięć plików aplikacji opublikowanych na GitHub Pages odpowiadało [sprawdzonej wersji repozytorium](https://github.com/przepan-lab/lista-zakupow/tree/583834b502b2f3513998d95fb8e2474f78ffbbeb). Próby wykonano na fikcyjnych danych w Chromium z emulacją dotyku i szerokością ekranu 360 px.

| Obszar | Wynik |
| --- | --- |
| Codzienne zakupy | Sprawdzono dodawanie, polską kolejność obu grup, zmianę statusu, wyszarzenie i przekreślenie, blokadę duplikatów, podpowiedź z literówką i przywracanie z podpowiedzi. |
| Edycja i dotyk | Przytrzymanie i zwolnienie otworzyło właściwy towar bez zaznaczenia pola. Przewinięcie listy nie otworzyło edycji. Sprawdzono zmianę nazwy, odrzucenie duplikatu oraz anulowanie i potwierdzenie usunięcia. |
| Wygląd na małym ekranie | Oba motywy działają. Zwykły jednoliniowy wiersz miał 42 px. Styl określa wysokość minimalną, więc długa nazwa może zająć kilka wierszy. |
| Zapis i kopie | Dane przetrwały ponowne otwarcie. Eksport i ponowny import odtworzyły nazwy i oba statusy. Anulowanie, powtórzona nazwa, błędny format i nieobsługiwana wersja nie zastąpiły listy. |
| Offline i aktualizacja | Po odłączeniu lokalnego serwera listę można było otworzyć, zmienić i przeładować. Próbna zmiana wersji pod tym samym adresem zachowała dane, usunęła starą pamięć podręczną i udostępniła nową stronę offline. |

### Problemy do decyzji właściciela

- **Ryzyko nadpisania listy po błędzie odczytu.** W próbie z uszkodzonym zapisem pojawiło się ostrzeżenie i pusta lista. Stary zapis nadal istniał, ale dodanie pierwszego towaru go zastąpiło. W pierwszej kolejności warto zabezpieczyć pierwotny zapis przed nadpisaniem i umożliwić odzyskanie go do pliku.
- **Zmiana widoczna po błędzie zapisu.** Przy wymuszonej odmowie zapisu towar pojawił się na ekranie wraz z ostrzeżeniem, a po przeładowaniu zniknął. Szczególnie przy imporcie warto uzależnić komunikat o powodzeniu od rzeczywistego zapisu. Obecny import może jednocześnie pokazać „Wczytano kopię listy” i ostrzeżenie o błędzie.
- **Komunikat o uszkodzonym pliku.** Początek komunikatu jest po polsku, ale treść błędu składni JSON pochodzi z przeglądarki. W teście część tekstu była po angielsku. Można ją zastąpić krótkim polskim objaśnieniem.
- **Edycja w dwóch oknach.** Karty odbierają zmiany z innych kart, lecz każda zapisuje całą listę. Przy jednoczesnych zmianach późniejszy zapis może zastąpić wcześniejszą zmianę. To ryzyko wynikające z kodu. Jeśli właściciel używa kilku okien naraz, warto uwzględnić ten przypadek w kolejnej poprawce.

Na fizycznym Samsungu z Brave pozostają do potwierdzenia wygoda gestów, działanie systemowego wyboru pliku oraz uruchomienie i aktualizacja z ikony na ekranie głównym.
