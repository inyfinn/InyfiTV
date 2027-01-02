# InyfiTV

InyfiTV to przeglądarka na telefon, tablet i Android TV. Czytaj mangę, oglądaj anime i wracaj do miejsca, w którym skończyłeś. Aplikację obsłużysz dotykiem albo pilotem.

**[Pobierz InyfiTV.apk na Androida](https://github.com/inyfinn/InyfiTV/releases/latest/download/InyfiTV.apk)** · [Wszystkie wydania](https://github.com/inyfinn/InyfiTV/releases)

![Ekran startowy InyfiTV](docs/start.png)

## Pierwsze uruchomienie

Zainstaluj tylko APK i otwórz **Ustawienia → Integracje**. Wybierz potrzebne usługi w dowolnej kolejności. Uruchomienie aplikacji nie wymaga konta u wydawcy.

| Chcę | Wybieram | Co będzie potrzebne |
| --- | --- | --- |
| Tłumaczyć lokalnie | Tłumacz na urządzeniu | Pakiet językowy |
| Skorzystać z konta na stronie ChatGPT lub Claude | Wybierz rozmowę | Kopiowanie dialogów i odpowiedzi |
| Tłumaczyć rozdział automatycznie | Połącz API | Własny klucz i rozliczenia u dostawcy API |
| Zachować ustawienia czytania | Synology, Nextcloud lub WebDAV | Folder HTTPS z prawem zapisu |
| Korzystać z własnego serwera biblioteki | Synology → Uruchom nową bibliotekę | Synology lub Linux z Docker Compose v2 |
| Dodać narzędzia do czatu | Uruchom własną bramkę | Własna domena z publicznym HTTPS, Docker i możliwość dodania wtyczki MCP w czacie |

**Bez serwera** wybierz ChatGPT lub Claude. Otwórz stronę i zaloguj się u dostawcy. Wróć do InyfiTV, wybierz rozmowę i wypróbuj jedno zdanie. Wklej skopiowany tekst do rozmowy, a całą odpowiedź do czytnika. W rozdziale aplikacja połączy dialogi w partie i sprawdzi, czy odpowiedź pasuje do danej partii. Używaj materiałów, które możesz przesłać wybranemu dostawcy.

**Przez API** podaj klucz w oknie Androida. Wybierz model i przed wysłaniem przykładu sprawdź stawki. Lista modeli potwierdza dostęp do konta API. Udane tłumaczenie potwierdza, że model obsługuje potrzebny format. Klucz jest przechowywany na czas sesji aplikacji. Koszty zależą od modelu i ilości tekstu.

**Kopia w chmurze** obejmuje wybrane preferencje czytania. Rozdziały, historia, konta i adresy usług są poza tą kopią. Zapis wymaga potwierdzenia. Żeby otworzyć pliki, użyj „Folder z mangami”, jeśli dostawca udostępnia foldery Androidowi. Pełna biblioteka InyfiTV działa jako osobna usługa.

**Bramka MCP** obsługuje jednego właściciela. Użytkownik kopiuje adres wtyczki w InyfiTV, dodaje ją w ChatGPT lub Claude i potwierdza dostęp na swojej domenie. Do rozmowy trafiają tylko zlecenia przekazane przez właściciela do tej kolejki. Po restarcie bramki potrzebna jest ponowna autoryzacja. Zgoda trwa maksymalnie siedem dni. Nie wpisuj klucza telefonu ani kodu właściciela do rozmowy.

Istniejącą instalację można aktualizować bez odinstalowywania. Nie wylogowuj się ze swojej biblioteki na potrzeby testu nowego użytkownika. Do takiego testu użyj osobnego profilu systemu.

## Najważniejsze funkcje

- Czytnik mangi z lokalną biblioteką, zapamiętywaniem postępów i tłumaczeniem na urządzeniu po pobraniu pakietów językowych.
- Nocne czytanie z regulacją tła oraz nasycenia. Rozjaśnienie telefonu wyłącza filtr. Przycisk 0% usuwa zapamiętane przyciemnienie.
- Osobne ustawienia dla ChatGPT, Claude i Synology. Podłączenie usług jest opcjonalne i wymaga własnego dostępu. Wywołania API mogą być płatne.
- Synchronizacja wybranych ustawień czytnika ze sparowanym telewizorem po zatwierdzeniu oraz opcjonalna kopia na własnym serwerze.
- Ciemny interfejs dostosowany do ekranów telewizorów.
- Start jak w serwisie VOD: odcinek, który oglądasz, z minutą, w której skończyłeś, i kolejka seriali ze wszystkich stron.
- Szukanie anime naraz na shinden.pl, ogladajanime.pl i naszeanime.pl: wyniki z oznaczeniem źródła, sezonem i częścią.
- Własne oceny serii (1–10) widoczne na kartach.
- Tryb uczenia: pokazujesz aplikacji na nieznanej stronie, gdzie jest następny odcinek i lista odcinków.
- Ulubione strony w formie konfigurowalnych kafelków.
- Zmiana nazw, kolorów i kolejności zakładek.
- Sekcja „Oglądaj dalej” z ręcznie dodawanymi stronami.
- Wbudowany odtwarzacz z trzema motywami; przewijanie o 10 sekund bez zasłaniania napisów.
- Blokowanie reklam, wyskakujących okien i przekierowań z osadzonych odtwarzaczy.
- „Otwórz w odtwarzaczu InyfiTV” z menu strony (przytrzymaj OK).
- Trzy tryby sterowania: kursor, hybrydowy (kursor przyciągany do przycisków) i kafelkowy.
- Kursor z regulacją wyglądu, rozmiaru i prędkości; przewijanie przy krawędzi ekranu.
- Pytania wyświetlane przez strony obsługiwane strzałkami i OK.
- Pływający pasek nawigacyjny przeglądarki.
- Wpisywanie tekstu, adresów i danych logowania z telefonu.
- Historia przeglądania i obsługa kart.
- Aktualizacje bezpośrednio z poziomu aplikacji.

## Przeglądanie stron

Pływający pasek zapewnia dostęp do najważniejszych funkcji przeglądarki bez konieczności opuszczania aktualnie otwartej strony.

![Pływający pasek nawigacyjny](docs/pasek.png)

## Personalizacja ekranu startowego

Przytrzymaj OK na wybranym kafelku, aby zmienić jego nazwę, kolor, pozycję lub usunąć go z ekranu startowego.

![Menu konfiguracji kafelka](docs/menu-kafelka.png)

## Telefon zamiast klawiatury

Nie musisz wpisywać długich adresów ani danych logowania za pomocą pilota.

1. Połącz telefon i telewizor z tą samą siecią domową.
2. Wybierz ikonę telefonu na pasku przeglądarki.
3. Zeskanuj wyświetlony kod QR.
4. Korzystaj z klawiatury telefonu, przesyłaj linki lub uzupełniaj dane logowania.

Gdy na telewizorze pojawi się formularz logowania, w prawym dolnym rogu wyświetla się dymek z kodem QR. Zeskanuj go aplikacją InyfiTV na telefonie i zaloguj się tam: telewizor zaloguje się sam. Jeśli jesteś już zalogowany na telefonie, wybierz „Przenieś logowanie tej strony na telewizor”. Telefon pamięta kilka telewizorów naraz.

![Panel sterowania na telefonie](docs/telefon.png)

Połączenie nie wymaga zewnętrznego serwera ani instalowania dodatkowej aplikacji na telefonie.

> **Uwaga:** w obecnej wersji komunikacja między telefonem a telewizorem nie jest szyfrowana. Korzystaj z niej tylko w zaufanej sieci domowej.

## Szukanie anime

Pole szukania na Starcie ma dwa tryby: „Przeglądarka” (adres albo wyszukiwarka) i „Anime”. W trybie Anime wpisujesz tytuł raz, a aplikacja w tle szuka go na Twoich stronach i układa wyniki seriami i sezonami. Przy każdym wyniku widać, skąd jest: bąbelek z nazwą strony, pasek z literami albo podpis (do wyboru w Ustawienia → Wygląd). OK otwiera serię, przytrzymane OK daje menu: obejrzyj odcinek 1, dodaj do ulubionych, dodaj do „Oglądaj dalej”.

## Odtwarzacz

Filmy ze stron otwierają się we własnym odtwarzaczu InyfiTV, z przyciskami poprzedniego i następnego odcinka oraz wyborem źródła („Źródło”). Opening i ending są rozpoznawane po dźwięku: zaznaczasz je raz, a w kolejnych odcinkach aplikacja rozpoznaje tę samą muzykę, nawet w innej minucie. Motyw odtwarzacza („Krawędź”, „Cień”, „Kapsuła”) wybierasz w ustawieniach wideo.

- Jakość do wyboru w panelu: Auto, Najwyższa albo konkretny wariant z bitrate.
- Dokładanie klatek (24 → 60 kl./s) w trybie Lekkim albo Pełnym.
- Tunelowanie z samonaprawą: gdy urządzenie gubi przy nim dźwięk, odtwarzacz sam przechodzi na zwykłą ścieżkę.
- Przycisk następnego odcinka na 3 s przed końcem: mały przycisk albo karta z miniaturą.

![Odtwarzacz InyfiTV](docs/odtwarzacz.png)

## Instalacja i aktualizacja

1. [Pobierz InyfiTV.apk](https://github.com/inyfinn/InyfiTV/releases/latest/download/InyfiTV.apk) na telefon, tablet lub telewizor z Androidem.
2. Otwórz plik i potwierdź instalację. Jeśli aktualizujesz InyfiTV, zachowaj dotychczasową aplikację i jej dane.
3. Kolejne wersje znajdziesz w menu **Ustawienia → Informacje → Aktualizacje → Sprawdź aktualizacje**.

Wystarczy jedno APK. Jeśli masz już działającą bibliotekę na serwerze, połącz się z nią w Integracjach. Instalacja serwera dotyczy tylko osób, które chcą uruchomić własną usługę od zera.

## W przygotowaniu

- Następny odcinek przygotowywany w tle na stronach, które ładują film skryptem (ogladajanime.pl, naszeanime.pl).
- Tryb uczenia na telefonie i używanie nauczonych pól szukania i logowania.

## Status projektu

InyfiTV jest obecnie w fazie beta i jest aktywnie rozwijane. Niektóre strony internetowe mogą działać nieprawidłowo ze względu na zastosowane przez nie zabezpieczenia lub wymagania techniczne.

To repozytorium służy do publikowania wydań aplikacji i aktualizacji.

## Zgłaszanie błędów

Problemy oraz sugestie dotyczące nowych funkcji można zgłaszać w sekcji [Issues](https://github.com/inyfinn/InyfiTV/issues).

W przypadku błędu warto podać model telewizora, wersję Android TV, wersję aplikacji oraz opis problemu.

## Licencja i pochodzenie

InyfiTV powstało na bazie otwartego projektu [TV Bro](https://github.com/truefedex/tv-bro), z zachowaniem warunków jego licencji.
