<!--
{
    "source": "https://docs.joomla.org/Help4.x:Redirects:_Links",
    "title": "Przekierowania: linki",
    "description": " ",
    "author": ""
}
-->

## Opis

Strona *Przekierowania: linki* wyświetla listę bieżących przekierowań witryny internetowej.

Komponent przekierowań służy do przekierowywania adresów URL stron internetowych, które już nie istnieją w witrynie, na działające strony internetowe. Adres URL, z którego ma nastąpić przekierowanie, nie może działać ani faktycznie ładować strony internetowej. Może to być adres URL strony internetowej, którą wyłączono.

Określony podczas tworzenia przekierowania adres *Wygasły adres URL* powinien być pełnym adresem URL wpisywanym w przeglądarce internetowej. Komponent wyświetla na liście przekierowań tylko końcową część źródłowego adresu URL.

Określony podczas tworzenia przekierowania *Nowy adres URL* również musi być pełnym adresem URL. Aby utworzone przekierowania działały, w opcjach *Konfiguracji globalnej* instalacji Joomla! należy włączyć opcję *Używaj przepisywania adresów URL*.

### Wspólne elementy

Niektóre elementy tej strony zostały omówione w osobnych artykułach pomocy:

* [Paski narzędzi](jdocmanual?article=help/common-elements/toolbars).
* [Filtry listy](jdocmanual?article=help/common-elements/list-filters).
* [Nagłówki kolumn listy](jdocmanual?article=help/common-elements/list-column-headers).
* [Paginacja listy](jdocmanual?article=help/common-elements/list-pagination).

## Jak uzyskać dostęp

- W menu administratora wybierz **System → Panel zarządzania → Przekierowania**.

## Zrzut ekranu

![Linki przekierowań](../../../pl/images/redirects/redirects-links/01-links-list.png)

## Nagłówki kolumn

- **Wygasły adres URL** Adres URL, który jest przekierowywany w witrynie. Na tej liście wyświetlana jest tylko część adresu URL dotycząca strony internetowej.
- **Nowy adres URL** Docelowy adres URL przekierowania.
- **Strona odsyłająca** Strona internetowa odsyłająca do przekierowania.
- **Data utworzenia** Data utworzenia elementu (artykułu, kategorii itd.).
- **Trafienia 404** Liczba trafień 404 dla tego adresu URL.
- **Kod stanu** Kod stanu strony.

## Wskazówki

- Aby przekierowania działały, należy włączyć opcję **Używaj przepisywania adresów URL** w opcjach **Konfiguracji globalnej** instalacji Joomla!. Należy również pamiętać, że samo włączenie opcji *Używaj przepisywania adresów URL* nie wystarczy. Należy dodatkowo zmienić nazwę pliku `htaccess.txt` w katalogu witryny, w którym zainstalowano Joomla!, na `.htaccess` lub na inną nazwę pliku wymaganą przez serwer internetowy Apache dla dodatkowych dyrektyw konfiguracyjnych. W pliku konfiguracyjnym Apache ustawienie to nosi nazwę `AccessFileName`, a domyślnie ma wartość `.htaccess`.

*Przetłumaczone przez openai.com*