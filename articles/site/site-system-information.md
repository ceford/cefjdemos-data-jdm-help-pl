<!--
{
    "source": "https://docs.joomla.org/Help4.x:Site_System_Information",
    "title": "Informacje o systemie",
    "description": " ",
    "author": ""
}
-->

## Opis

Strona *Informacje o systemie* zawiera informacje o środowisku
serwera hosta. Dostępnych jest pięć różnych paneli kart: Informacje o systemie,
Ustawienia PHP, Plik konfiguracyjny, Uprawnienia do folderów oraz Informacje o PHP.
Każdy panel zawiera szczegółowe informacje dotyczące danego aspektu witryny.
Jest to pomocne podczas rozwiązywania problemów z konfiguracją.

- Należy pamiętać, że żadnych z tych ustawień nie można zmienić w tych panelach.
  Należy to zrobić w różnych miejscach instalacji Joomla!,
  zależnie od konkretnego ustawienia.
- Niektóre ustawienia można zmienić na stronie Konfiguracja globalna. Inne
  zależą od konfiguracji serwera hosta i nie można ich zmienić z poziomu Joomla!.

### Wspólne elementy

Niektóre aspekty tej strony opisano w osobnych artykułach pomocy:

* [Paski narzędzi](jdocmanual?article=help/common-elements/toolbars).

## Jak uzyskać dostęp

- W menu administratora wybierz **System → Panel informacyjny → Informacje o systemie**.

## Zrzut ekranu

![panel główny](../../../en/images/site/site-system-information/01-system-information-tab.png)

## Karty formularza

### Karta Informacje o systemie

- **PHP Built on** Zawiera informacje o głównym systemie operacyjnym,
  na którym działa serwer WWW obsługujący Joomla.
- **Typ bazy danych** Określa typ bazy danych używanej przez
  instalację Joomla.
- **Wersja bazy danych** Zawiera informacje o bieżącej wersji bazy danych MySQL
  używanej przez instalację Joomla.
- **Porównywanie znaków w bazie danych** Określa sposób zorganizowania bazy danych MySQL dla
  informacji używanych przez Joomla!.
- **Porównywanie znaków połączenia z bazą danych** Określa zestaw znaków i sposób porównywania znaków
  w bazie danych.
- **Wersja PHP** Zawiera informacje o bieżącej wersji skryptu serwera PHP
  używanego przez tę instalację Joomla.
- **Serwer WWW** Zawiera informacje o bieżącym typie i wersji serwera WWW,
  na którym działa instalacja Joomla!.
- **Interfejs serwera WWW do PHP** Skrypt umożliwiający komunikację
  między serwerem WWW (w większości przypadków Apache) a językiem skryptowym PHP.
- **Wersja Joomla!** Zawiera informacje o bieżącej wersji Joomla!. Zaleca się,
  aby zawsze była aktualna i korzystała z bieżącego stabilnego wydania.
- **Agent użytkownika** Podsumowanie informacji o systemie operacyjnym i przeglądarce
  lokalnego komputera bieżącego użytkownika, używane do utworzenia
  unikatowego identyfikatora sesji na potrzeby dostępu i funkcjonalności w witrynie
  Joomla!.

### Karta Ustawienia PHP

![panel główny](../../../en/images/site/site-system-information/02-php-settings-tab.png)

Ten ekran wyświetla informacje o ustawieniach PHP. Jeśli którekolwiek z nich
jest wyróżnione jako nieprawidłowe, należy je poprawić.

- **Tryb bezpieczny** Zalecane ustawienie: WYŁĄCZONE
- **Open basedir** Zalecane ustawienie: Zależne od witryny
- **Wyświetlanie błędów** Zalecane ustawienie: WYŁĄCZONE
- **Krótkie znaczniki otwierające** Zalecane ustawienie: WŁĄCZONE
- **Przesyłanie plików** Zalecane ustawienie: WŁĄCZONE
- **Magiczne cudzysłowy** Zalecane ustawienie: WYŁĄCZONE
- **Rejestrowanie zmiennych globalnych** Zalecane ustawienie: WYŁĄCZONE
- **Buforowanie danych wyjściowych** Zalecane ustawienie: WYŁĄCZONE
- **Ścieżka zapisu sesji** Zalecane ustawienie: Zależne od witryny
- **Automatyczne uruchamianie sesji** Zalecane ustawienie: 0
- **Obsługa XML** Zalecane ustawienie: TAK
- **Obsługa Zlib** Zalecane ustawienie: TAK
- **Natywna obsługa ZIP** Zalecane ustawienie: TAK
- **Wyłączone funkcje** Zalecane ustawienie: Zależne od witryny
- **Obsługa ciągów wielobajtowych (mbstring)** Zalecane ustawienie: TAK
- **Dostępność Iconv** Zalecane ustawienie: TAK
- **Maksymalna liczba zmiennych wejściowych** Zalecane ustawienie: 2500

### Karta Plik konfiguracyjny

![panel główny](../../../en/images/site/site-system-information/03-configuration-file-tab.png)

Ta karta wyświetla zawartość bieżącego pliku Joomla! *configuration.php*,
który jest przechowywany w katalogu `path-to-joomla-root`. Ten plik jest tworzony
automatycznie podczas pierwszej instalacji Joomla!; zapisywana jest w nim większość
zmian wprowadzonych w sekcji Konfiguracja globalna Joomla!. Należy pamiętać,
że żadnych ustawień nie można zmienić na tej stronie. Użyj Konfiguracji globalnej,
aby wyświetlić więcej informacji o tych ustawieniach i je zmienić.

### Karta Uprawnienia do folderów

![panel główny](../../../en/images/site/site-system-information/04-folder-permissions-tab.png)

Ta karta wyświetla listę katalogów, do których serwer WWW powinien
mieć dostęp z prawem zapisu. Należy pamiętać, że wszystkie katalogi wymienione na tej
stronie powinny mieć status **Zapisywalny**. Jeśli tak nie jest, może być konieczna zmiana
uprawnień, aby można było pomyślnie zainstalować i używać Joomla!. Plik
configuration.php również znajduje się na liście i jest wyświetlany jako **Niezapisywalny**.

### Karta informacji o PHP

![pulpit główny](../../../en/images/site/site-system-information/05-php-information-tab.png)

Ta karta wyświetla ustawienia konfiguracyjne języka skryptowego PHP
działającego po stronie serwera, którego używa Joomla!, wraz ze wszystkimi
powiązanymi informacjami systemowymi, które składają się na konfigurację
serwera WWW. Jest to wynik działania zintegrowanego skryptu php.info
wbudowanego w Joomla!.

PHP jest zainstalowane i uruchomione na serwerze (stąd określenie „po
stronie serwera”), dlatego wszystkie ustawienia są wprowadzane na serwerze.
Odwiedzający witrynę nie musi mieć uruchomionego niczego specjalnego na
swoim komputerze lokalnym, aby wyświetlać witrynę lub korzystać z
dodatkowych funkcji, które PHP udostępnia witrynie.

W tym miejscu wyświetlane są wszystkie ustawienia, które mogą być potrzebne.
Wszelkie wymagane zmiany należy wprowadzić w pliku *php.ini* oraz innych
plikach konfiguracyjnych serwera WWW.

Zakres kontroli właściciela witryny nad tymi informacjami zależy od tego,
czy jest on właścicielem serwera, czy też dostawca hostingu elastycznie
podchodzi do potrzeb swoich klientów.

Dobrą praktyką jest poznanie ograniczeń konkretnej instalacji serwera.
Dane wyświetlane na tym ekranie służą do uzyskania szczegółowych informacji
o sposobie implementacji PHP na serwerze.

Pełne informacje dotyczące danych zawartych na karcie informacji o PHP można
znaleźć pod adresem: [http://php.net/phpinfo](http://php.net/phpinfo).

## Wskazówki

- Jeśli występują problemy z instalowaniem rozszerzeń, przesyłaniem plików
  lub zmienianiem opcji konfiguracji, sprawdź kartę Uprawnienia katalogów,
  aby upewnić się, że masz uprawnienia do zapisywania plików na serwerze
  WWW. Wartość *Stan* katalogów powinna wynosić *Zapisywalny*. Jeśli tak nie
  jest, możesz nie mieć możliwości przesyłania ani edytowania plików w tych
  katalogach.
- Podczas szukania pomocy w rozwiązywaniu problemów z konfiguracją, na
  przykład na forum Joomla!, bardzo pomocne jest opublikowanie konkretnych
  informacji o instalacji Joomla!. Ta strona ułatwia znalezienie wszystkich
  tych informacji w jednym miejscu. Jeszcze lepszym rozwiązaniem jest użycie
  narzędzia **Forum Post Assistant**, opisanego na górze poszczególnych stron
  forum Joomla, takich jak forum [General Questions](https://forum.joomla.org/viewforum.php?f=834).

*Przetłumaczone przez openai.com*