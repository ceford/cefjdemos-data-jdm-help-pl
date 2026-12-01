<!--
{
    "source": "https://docs.joomla.org/Help4.x:Extensions:_Discover",
    "title": "Rozszerzenia: Wykrywanie",
    "description": " ",
    "author": ""
}
-->

## Opis

Ta strona umożliwia wykrywanie rozszerzeń, które nie przeszły przez
standardowy proces instalacji. Na przykład niektóre rozszerzenia mają zbyt duży
rozmiar pliku, aby można było je przesłać za pomocą interfejsu internetowego
z powodu ograniczeń środowiska hostingu. Korzystając z tej funkcji, możesz
przesłać pliki rozszerzenia bezpośrednio na serwer internetowy za pomocą
innych środków, takich jak FTP lub SFTP, i umieścić te pliki rozszerzenia
w odpowiednim katalogu. Następnie możesz użyć funkcji wykrywania, aby znaleźć
nowo przesłane rozszerzenie i aktywować je w swojej instalacji Joomla!.
Operacja wykrywania umożliwia także wykrycie i zainstalowanie wielu rozszerzeń
jednocześnie. Rozszerzenie można zainstalować za pomocą funkcji wykrywania,
wykonując następujące kroki:

1. Prześlij nieskompresowane pliki rozszerzenia do odpowiedniego katalogu
   w swojej instalacji Joomla!. Na przykład, jeśli chcesz przesłać rozszerzenie
   szablonu witryny do swojej instalacji Joomla!, utwórz katalog rozszerzenia
   szablonu w podkatalogu /templates swojej instalacji Joomla!. Następnie prześlij
   pliki rozszerzenia szablonu do tego katalogu.
2. Po przesłaniu plików rozszerzenia wróć do strony Wykrywanie w Menedżerze
   rozszerzeń i wybierz przycisk **Wykryj** na pasku narzędzi. Spowoduje to
   rozpoczęcie wyszukiwania, które przeszuka katalogi rozszerzeń Joomla!,
   szukając niezainstalowanych rozszerzeń.
3. Jeśli przesłane rozszerzenie jest zgodne z używaną wersją Joomla! i
   nie jest jeszcze zainstalowane, pojawi się na liście
   wykrytych rozszerzeń na tej stronie.
4. Zaznacz pole wyboru po lewej stronie wykrytego rozszerzenia, a następnie
   wybierz przycisk **Zainstaluj** na pasku narzędzi. Spowoduje to zainstalowanie
   rozszerzenia w Twojej instalacji Joomla!.

### Wspólne elementy

Niektóre elementy tej strony zostały opisane w osobnych
artykułach pomocy:

* [Paski narzędzi](jdocmanual?article=help/common-elements/toolbars).
* [Filtry listy](jdocmanual?article=help/common-elements/list-filters).
* [Nagłówki kolumn listy](jdocmanual?article=help/common-elements/list-column-headers).
* [Sortowanie elementów listy](jdocmanual?article=help/common-elements/list-ordering).
* [Paginacja listy](jdocmanual?article=help/common-elements/list-pagination).

## Jak uzyskać dostęp

- Wybierz **System → Panel instalacji → Wykrywanie** z menu administratora.

## Zrzut ekranu

![Lista wykrytych rozszerzeń](../../../pl/images/extensions/extensions-discover/01-discover-list.png)

## Nagłówki kolumn

- **Nazwa** Nazwa rozszerzenia.
- **Lokalizacja** Wskazuje, czy jest to rozszerzenie witryny, czy administratora.
- **Typ** Typ rozszerzenia – moduł, dodatek, szablon, język.
- **Wersja** Numer wersji rozszerzenia.
- **Data** Data wydania rozszerzenia.
- **Autor** Autor rozszerzenia.
- **Katalog** Jeśli rozszerzenie jest dodatkiem, wyświetlany jest tutaj podkatalog
  w katalogu /plugins instalacji Joomla!, w którym znajduje się rozszerzenie.
  Domyślnie Joomla! ma w katalogu Plugins następujące podkatalogi, z których
  każdy reprezentuje inny typ zdefiniowanych dodatków: authentication, content,
  editors, editors-xtd, extension, search, system, user.
- **ID** Numer ID. Unikatowo przypisany numer identyfikacyjny tego wpisu.
  Jest automatycznie przypisywany przez Joomla! i służy do wewnętrznej
  identyfikacji wpisu. Tego numeru nie można zmienić.

## Wskazówki

- Jeśli chcesz zainstalować wiele rozszerzeń, możesz przesłać je wszystkie
  do odpowiednich katalogów swojej instalacji Joomla!, a następnie użyć tego
  ekranu, aby wykryć je wszystkie w ramach jednej operacji. Następnie możesz
  zainstalować wszystkie rozszerzenia w jednym kroku, zaznaczając je wszystkie
  i wybierając przycisk **Zainstaluj** na pasku narzędzi.

*Przetłumaczone przez openai.com*