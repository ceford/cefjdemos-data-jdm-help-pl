<!--
{
    "source": "https://docs.joomla.org/Help4.x:Site_Global_Configuration",
    "title": "Konfiguracja globalna",
    "description": " ",
    "author": ""
}
-->

## Opis

Ekran konfiguracji globalnej umożliwia skonfigurowanie witryny Joomla
za pomocą własnych ustawień. Ustawienia dokonane na tym ekranie dotyczą
całej witryny.

### Wspólne elementy

Niektóre aspekty tej strony zostały omówione w osobnych artykułach pomocy:

* [Paski narzędzi](jdocmanual?article=help/common-elements/toolbars).
* [Karta uprawnień](jdocmanual?article=help/common-elements/edit-permissions).

## Jak uzyskać dostęp

- Wybierz **Panel systemu → Konfiguracja globalna** z pulpitu startowego. Lub...
- Wybierz **System → Panel konfiguracji → Konfiguracja globalna** z menu administratora.

## Zrzut ekranu

![karta witryny konfiguracji globalnej](../../../pl/images/site/site-global-configuration/01-site-tab.png)

## Pola formularza

### Karta witryny

#### Panel witryny

- **Nazwa witryny** Wprowadź nazwę witryny internetowej. Będzie ona używana
  w różnych miejscach (na przykład na pasku tytułu przeglądarki zaplecza i stronach
  witryny w trybie offline).
- **Witryna offline** Wybierz, czy dostęp do strony frontowej jest dostępny.
- **Komunikat offline**
    - *Ukryj*
    - *Użyj niestandardowego komunikatu* Komunikat korzysta z wartości określonej
      w polu *Niestandardowy komunikat*.
    - *Użyj domyślnego komunikatu języka witryny* Komunikat korzysta z wartości
      określonej w pliku ini języka witryny.
- **Obraz offline** Wybierz obraz, który ma być wyświetlany na stronie
    offline. Upewnij się, że obraz ma mniej niż 400 pikseli szerokości.
- **Edycja strony frontowej** Wybierz edycję modułów i pozycji menu.
- **Edytor domyślny** Wybierz domyślny edytor tekstu. Zarejestrowani użytkownicy
  będą mogli zmienić swoje preferencje w danych osobowych.
- **Domyślna CAPTCHA** Wybierz domyślną CAPTCHA dla witryny. Może być konieczne
  wprowadzenie wymaganych informacji we wtyczce CAPTCHA.
- **Domyślny poziom dostępu** Wybierz domyślny poziom dostępu dla nowych
  elementów.
- **Domyślny limit listy** Ustawia domyślną długość list w zapleczu dla wszystkich
  użytkowników.
- **Domyślny limit kanału** Wybierz liczbę elementów treści wyświetlanych
  w kanałach.
- **Adres e-mail kanału** Kanały informacyjne RSS i Atom zawierają adres e-mail
  autora.
  - *E-mail autora* Dołącz do kanału informacyjnego adres e-mail autora artykułu
    z profilu użytkownika.
  - *E-mail witryny* Dołącz adres *E-mail nadawcy* witryny do każdego artykułu.

#### Panel metadanych

- **Opis meta witryny** Wprowadź opis całej witryny, który ma być używany
  przez wyszukiwarki.
- **Roboty** Instrukcje dla robotów.
  - *index, follow* Indeksuj tę stronę i podążaj za zawartymi na niej linkami.
  - *noindex, follow* Nie indeksuj tej strony, ale nadal podążaj za linkami
    na stronie. Możesz na przykład użyć tej opcji dla strony mapy witryny,
    na której chcesz, aby linki były indeksowane, ale nie chcesz, aby ta strona
    była wyświetlana w wyszukiwarkach.
  - *index, nofollow* Indeksuj tę stronę, ale nie podążaj za żadnymi linkami
    na stronie. Możesz na przykład użyć tej opcji dla kalendarza wydarzeń,
    gdy chcesz, aby strona była wyświetlana w wyszukiwarkach, ale nie chcesz
    indeksować każdego wydarzenia.
  - *noindex, nofollow* Nie indeksuj tej strony ani nie podążaj za żadnymi linkami
    na stronie.
- **Prawa do treści** Opisz, jakie prawa mają inni do korzystania z tej
  treści. Informacja ta jest przekazywana wyszukiwarkom za pomocą znacznika meta
  `rights` w sekcji head dokumentu HTML.
- **Znacznik meta autora** Wyświetlaj znacznik meta autora podczas przeglądania artykułów.
- **Wersja Joomla** Określa, czy znacznik meta `generator` w nagłówku dokumentu
  HTML strony frontowej i kanałów Atom zawiera dokładną wersję witryny Joomla.
  Ze względów bezpieczeństwa zaleca się jego ukrycie.

#### Panel SEO

- **Przyjazne adresy URL dla wyszukiwarek** Wybierz, czy adresy URL mają być zoptymalizowane
  pod kątem wyszukiwarek.
- **Używaj przepisywania adresów URL**
  - *Apache i Litespeed* Zmień nazwę `htaccess.txt` na `.htaccess`.
  - *IIS* Zmień nazwę `web.config.txt` na `web.config`.
  - *NginX* musisz skonfigurować serwer.
  - *Inne* W razie wątpliwości skonsultuj się z firmą hostingową
- **Dodaj przyrostek do adresu URL** Jeśli tak, system doda do adresu URL przyrostek
  na podstawie typu dokumentu.
- **Aliasy Unicode** Wybierz między transliterowanymi aliasami a aliasami Unicode.
  Domyślnie używana jest transliteracja.
- **Nazwa witryny w tytułach stron** Rozpoczynaj lub kończ wszystkie tytuły stron
  nazwą witryny (na przykład *Nazwa mojej witryny - Nazwa mojego artykułu*).

#### Panel plików cookie

- **Domena plików cookie** Domena używana podczas ustawiania plików cookie sesji.
  Jeśli plik cookie ma być ważny dla wszystkich subdomen, poprzedź domenę kropką.
- **Ścieżka plików cookie** Ścieżka, dla której plik cookie powinien być ważny.

### Karta systemu

![karta systemu konfiguracji globalnej](../../../pl/images/site/site-global-configuration/02-system-tab.png)

#### Panel debugowania

- **System debugowania** Jeśli włączone, będą wyświetlane informacje diagnostyczne, tłumaczenia językowe oraz błędy SQL (jeśli wystąpią). Informacje będą wyświetlane u dołu każdej strony przeglądanej w zapleczu i witrynie Joomla. Nie zaleca się pozostawiania włączonego trybu debugowania podczas działania witryny produkcyjnej.
- **Debugowanie języka** Włącz, aby zobaczyć wskaźniki debugowania `**...**` lub `??...??` w wynikach strony, w miejscach, gdzie pliki językowe Joomla są używane do tłumaczenia kluczy ciągów na ich przetłumaczone wartości. Pierwszy format wskazuje, że ciąg został pomyślnie przetłumaczony. Drugi wskazuje, że tekst został wprowadzony w zwykłym języku i nie może zostać przetłumaczony.
  - **Wyświetlanie języka** Wybierz, czy podczas debugowania ciągów językowych ma być wyświetlana stała językowa, czy wartość językowa.

#### Panel pamięci podręcznej

- **Pamięć podręczna systemu** Włącz buforowanie i ustaw jego poziom.
  - *Poziom zachowawczy* mniejsza pamięć podręczna systemu.
  - *Poziom progresywny* szybsza, większa pamięć podręczna systemu, obejmuje pamięć podręczną rendererów modułów. Nieodpowiedni dla bardzo dużych witryn.
  - **Mechanizm pamięci podręcznej**
    - *Plik* Natywny mechanizm buforowania oparty na plikach. Upewnij się, że foldery pamięci podręcznej mają możliwość zapisu.
  - **Buforowanie specyficzne dla platformy** Włącz, gdy wynik HTML na urządzeniach mobilnych różni się od wyniku na innych urządzeniach.
  - **Czas przechowywania w pamięci podręcznej (minuty)** Maksymalny czas w minutach, przez jaki plik pamięci podręcznej może być przechowywany przed odświeżeniem.
  - **Ścieżka do folderu pamięci podręcznej** Określ folder z możliwością zapisu, w którym mają być przechowywane pliki pamięci podręcznej, jeśli nie chcesz używać domyślnego folderu.

#### Panel sesji

- **Mechanizm sesji** Mechanizm, za pomocą którego Joomla identyfikuje użytkownika po połączeniu z witryną przy użyciu nietrwałych plików cookie.
  - *Baza danych* Mechanizm sesji oparty na bazie danych jest domyślnym mechanizmem, ponieważ jest jedynym, który Joomla może w pełni samodzielnie konfigurować i kontrolować.
  - *System plików* Mechanizm oparty na systemie plików będzie nieco wydajniejszy niż mechanizm bazodanowy, ale wymaga prawidłowej konfiguracji PHP; w przeciwnym razie spowoduje awarię, a Joomla stanie się całkowicie bezużyteczna.
    - *Ścieżka zapisu sesji* Wprowadź pełną ścieżkę systemu plików. Upewnij się, że ścieżka ma odpowiednie uprawnienia, aby PHP mogło odczytywać i zapisywać pliki, a jeśli włączone jest `session garbage collection`, także je usuwać. Jeśli ta ścieżka nie zostanie ustawiona, Joomla będzie korzystać z konfiguracji PHP `session.save_path INI` lub przełączy się na tymczasowy folder systemowy (zgodnie z definicją funkcji PHP sys_get_temp_dir()). Jeśli żadna z tych ścieżek nie jest skonfigurowana lub uprawnienia są nieprawidłowe, nastąpi awaria. Aby odzyskać działanie, edytuj plik configuration.php i ustaw `$session_handler = 'database'`.
  - *Inne mechanizmy* APCu, Memcached, Redis i WinCache korzystają z opcjonalnych rozszerzeń PHP i mogą być dostępne, jeśli system je obsługuje. APCu lub WinCache mogą nie być lepsze niż opcja *zwykłego* systemu plików. Mechanizmy Memcached i Redis są przesadą w przypadku Joomla w typowym środowisku hostingu współdzielonego. Tego typu mechanizmy sprawdzają się, jeśli wdrażasz Joomla w środowisku równoważenia obciążenia, w którym uczestniczy wiele serwerów i dane sesji aplikacji muszą być dostępne na wszystkich serwerach.
- **Czas trwania sesji (minuty)** Automatycznie wyloguj użytkownika po upływie wprowadzonej liczby minut bezczynności. Nie ustawiaj zbyt wysokiej wartości.
- **Współdzielone sesje** Po włączeniu sesja użytkownika jest współdzielona między częścią frontową i zapleczem witryny. Pamiętaj, że zmiana tej wartości unieważni wszystkie istniejące sesje w witrynie. Ta opcja nie jest dostępna, gdy opcja *Wymuszaj HTTPS* jest ustawiona na *Tylko administrator*.
- **Śledzenie metadanych sesji**
  - *Tak* Dodatkowe metadane dotyczące sesji użytkownika (w tym jego nazwa użytkownika, identyfikator użytkownika oraz informacja, do której aplikacji jest zalogowany) będą rejestrowane w tabeli sesji bazy danych.
  - *Nie* Funkcje zależne od tych danych będą niedostępne.

### Karta Serwer

![global configuration server tab](../../../pl/images/site/site-global-configuration/03-server-tab.png)

#### Panel serwera

- **Ścieżka do folderu plików tymczasowych** Określ zapisywalny folder do przechowywania
  plików tymczasowych.
- **Kompresja stron Gzip**
  - *Tak* Automatycznie kompresuj wygenerowane strony HTML za pomocą Gzip,
    zmniejszając ich rozmiar i zwiększając wynik szybkości witryny.
  - *Nie* Jeśli serwer już wykonuje tę czynność lub jeśli powoduje ona konflikty
    z rozszerzeniami innych firm.
- **Raportowanie błędów** Ten parametr określa poziom raportowania błędów,
  który ma być używany przez PHP w witrynie Joomla.
  - *Domyślne systemu* Pozostawia poziom raportowania błędów zgodny z ustawieniami
    serwera.
  - *Brak* Wyłącza raportowanie błędów.
  - *Proste* Zastępuje ustawienia serwera, aby zapewnić podstawowy poziom raportowania.
  - *Maksymalne* Zastępuje ustawienia serwera, aby umożliwić raportowanie wszystkich
    błędów. Jeśli witryna Joomla ulegnie awarii w takim stopniu, że nie będzie
    możliwe użycie strony administratora do włączenia raportowania błędów,
    możesz włączyć pełne raportowanie błędów, edytując plik
    `configuration.php`. Ustawienie `$error_reporting = 'maximum'` jest
    równoważne ustawieniu *Raportowanie błędów* na *Maksymalne*.
- **Wymuś HTTPS** Wymuś dostęp do witryny w wybranych obszarach wyłącznie
  za pomocą protokołu HTTPS (szyfrowanych połączeń HTTP z prefiksem protokołu
  https://), a także wymuś używanie bezpiecznych plików cookie. Uwaga: aby
  korzystać z tej opcji, musisz mieć włączony protokół HTTPS na serwerze.

#### Panel lokalizacji

- **Strefa czasowa witryny** Wybierz miasto z listy, aby skonfigurować sposób
  wyświetlania daty i godziny.

#### Panel usług internetowych

- **Włącz CORS** Cross-Origin Resource Sharing, czyli
  [CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS),
  umożliwia skryptom uruchomionym w przeglądarce interakcję z zasobami
  pochodzącymi z innego źródła.
  - **Access-Control-Allow-Origin** Określa źródło, któremu zezwolono na
    dostęp do usług internetowych w tej witrynie; wartość jest odsyłana
    w odpowiedzi na żądanie wstępne. Wartość domyślna: `*` (=wszystkie).
  - **Access-Control-Allow-Headers** Określa nagłówki odsyłane w odpowiedzi
    na żądanie wstępne. Wartość domyślna: `Content-Type,X-Joomla-Token`.
  - **Access-Control-Allow-Methods** Określa metody usług internetowych,
    którym zezwolono na dostęp do tej witryny; są one odsyłane w odpowiedzi
    na żądanie wstępne. Wartość domyślna: wszystkie metody dostępne dla żądanej trasy.

#### Panel serwera proxy

- **Za modułem równoważenia obciążenia** Jeśli witryna znajduje się za modułem
  równoważenia obciążenia lub odwrotnym serwerem proxy, włącz to ustawienie,
  aby adresy IP i inne konfiguracje w Joomla automatycznie to uwzględniały.
- **Włącz wychodzący serwer proxy** Niektórzy dostawcy hostingu domyślnie
  nie zezwalają witrynie na dostęp do sieci zewnętrznej i wymagają ręcznej
  konfiguracji wychodzącego serwera proxy.
  - **Host wychodzącego serwera proxy** Nazwa hosta (domeny) lub adres IP.
  - **Port wychodzącego serwera proxy**
  - **Nazwa użytkownika wychodzącego serwera proxy** Pozostaw puste, jeśli wychodzący
    serwer proxy nie wymaga uwierzytelniania.
  - **Hasło wychodzącego serwera proxy**

#### Panel bazy danych

- **Typ bazy danych** Typ używanej bazy danych, wybrany podczas procesu
  instalacji. Nie edytuj tego pola, chyba że jest to absolutnie konieczne
  (na przykład podczas przenoszenia bazy danych do nowego dostawcy hostingu).
- **Host** Nazwa hosta bazy danych wprowadzona podczas procesu instalacji.
  Nie edytuj tego pola, chyba że jest to absolutnie konieczne (na przykład
  podczas przenoszenia bazy danych do nowego dostawcy hostingu).
- **Nazwa użytkownika bazy danych** Nazwa użytkownika zapewniająca dostęp do bazy
  danych, wprowadzona podczas procesu instalacji. Nie edytuj tego pola, chyba
  że jest to absolutnie konieczne (na przykład podczas przenoszenia bazy danych
  do nowego dostawcy hostingu).
- **Hasło bazy danych** Hasło używane do uzyskiwania dostępu do bazy danych.
  Nie edytuj tego pola, chyba że jest to absolutnie konieczne (na przykład
  podczas przenoszenia bazy danych do nowego dostawcy hostingu).
- **Nazwa bazy danych** Nazwa bazy danych wprowadzona podczas procesu instalacji.
  Nie edytuj tego pola, chyba że jest to absolutnie konieczne (na przykład
  podczas przenoszenia bazy danych do nowego dostawcy hostingu).
- **Prefiks tabel bazy danych** Prefiks używany dla tabel bazy danych,
  utworzony podczas procesu instalacji. Nie edytuj tego pola, chyba że jest
  to absolutnie konieczne (na przykład podczas przenoszenia bazy danych
  do nowego dostawcy hostingu).
- **Szyfrowanie połączenia**
  - Domyślne (kontrolowane przez serwer)
  - Uwierzytelnianie jednokierunkowe
    - **Weryfikuj certyfikat serwera**
      - **Ścieżka do pliku CA** Ścieżka w systemie plików.
  - Uwierzytelnianie dwukierunkowe
    - **Ścieżka do pliku klucza prywatnego** Lokalizacja w systemie plików.
    - **Ścieżka do pliku certyfikatu** Lokalizacja w systemie plików.
    - **Weryfikuj certyfikat serwera**
      - **Ścieżka do pliku CA** Ścieżka w systemie plików.
    - **Obsługiwany zestaw szyfrów (opcjonalnie)** Nie trzeba podawać wartości
      (jest to zalecane wyłącznie dla doświadczonych użytkowników). Więcej
      szczegółów można znaleźć w dokumentacji używanej bazy danych.

#### Panel poczty

- **Wysyłanie poczty**
  - *Tak* Włącz wysyłanie poczty.
  - *Nie* Wyłącz wysyłanie poczty. Zaleca się przełączenie witryny w tryb
    offline podczas wyłączania funkcji poczty.
- **Wyłącz pocztę masową**
  - *Tak* Wyłącz funkcję wysyłania poczty masowej do użytkowników.
  - *Nie* Włącz funkcję wysyłania poczty masowej do użytkowników.
- **Adres e-mail nadawcy** Adres e-mail, który będzie używany do wysyłania
  wiadomości e-mail witryny.
- **Nazwa nadawcy** Tekst wyświetlany w polu nagłówka *Od:* podczas wysyłania
  wiadomości e-mail witryny. Zwykle jest to nazwa witryny.
- **Adres e-mail do odpowiedzi** Adres e-mail, który będzie używany do
  odbierania odpowiedzi użytkowników końcowych.
- **Nazwa do odpowiedzi** Tekst wyświetlany w polu nagłówka *Do:* podczas
  odpowiadania użytkowników końcowych na otrzymaną wiadomość e-mail.
- **Program pocztowy** Wybierz program pocztowy używany do dostarczania
  wiadomości e-mail witryny.

### Karta rejestrowania

![global configuration logging tab](../../../pl/images/site/site-global-configuration/05-text-filters-tab.png)

#### Panel rejestrowania

- **Ścieżka do folderu dziennika** Joomla może opcjonalnie przechowywać plik
  dziennika operacji własnych i rozszerzeń innych firm. Podaj bezwzględną ścieżkę
  do folderu, do którego PHP ma prawo zapisu; jeśli folderu brakuje lub nie ma
  on prawa zapisu, Joomla w ogóle się nie załaduje. Ze względów bezpieczeństwa
  nie należy używać folderu z dostępem ogólnosystemowym, takiego jak `/tmp`.
- **Rejestruj prawie wszystko** Rejestruje wszystko z wyjątkiem przestarzałych
  interfejsów API.
- **Rejestruj przestarzałe API** Rejestruje przestarzałe interfejsy API.

#### Panel niestandardowego rejestrowania

- **Priorytety rejestrowania** Można ich używać do zarządzania niestandardowym
  rejestrowaniem. Wybierz zdarzenia, które chcesz widzieć w pliku dziennika.
  Domyślnie wybrana jest opcja *Wszystkie*. Elementy można zaznaczać lub
  odznaczać, klikając listę rozwijaną.
- **Kategorie rejestrowania** Rozdzielana przecinkami lista kategorii dziennika,
  które należy uwzględnić lub wykluczyć. Typowe kategorie dziennika obejmują
  między innymi: `database`, `databasequery`, `database-error`, `deprecated` i
  `jerror`. Jeśli lista jest pusta, niestandardowe rejestrowanie jest wyłączone.
- **Tryb kategorii rejestrowania** Ustawia tryb dla powyższej listy kategorii
  dziennika.

### Karta filtrów tekstu

![global configuration text filters tab](../../../pl/images/site/site-global-configuration/05-text-filters-tab.png)

Te ustawienia filtrów tekstu będą stosowane do wszystkich pól edytora tekstu
przesyłanych przez użytkowników z wybranych grup.

Te opcje filtrowania zapewniają większą kontrolę nad kodem HTML przesyłanym
przez dostawców treści. Możesz ustawić filtrowanie tak restrykcyjnie lub tak
liberalnie, jak wymaga tego witryna. Filtrowanie jest opcjonalne, a ustawienia
domyślne zapewniają dobrą ochronę przed znacznikami często kojarzonymi z
atakami na witryny internetowe.

## Wskazówki

- Większość tych ustawień można skonfigurować raz, a następnie pozostawić bez zmian.
- Jeśli konieczne jest wprowadzenie większych modyfikacji, rozważ przełączenie
  witryny w tryb offline, aby je przetestować i upewnić się, że wszystko działa
  prawidłowo.
- Ustawienia są zapisywane w pliku `configuration.php` w katalogu głównym witryny.
  Uprawnienia tego pliku są ustawiane na tylko do odczytu (444) po wprowadzeniu
  zmian za pośrednictwem strony konfiguracji globalnej. Przed edycją za pomocą
  edytora tekstu należy nadać właścicielowi uprawnienia do zapisu (644).

*Przetłumaczone przez openai.com*