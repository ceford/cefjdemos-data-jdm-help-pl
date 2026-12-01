<!--
{
    "source": "https://docs.joomla.org/Help4.x:Maintenance:_Global_Check-in",
    "title": "Konserwacja: Globalne zwalnianie blokad",
    "description": " ",
    "author": ""
}
-->

## Opis

Rekord komponentu, na przykład artykuł, może zostać zablokowany przez użytkownika,
który otworzył go do edycji i nigdy nie zakończył sesji edycji. W takich przypadkach
inni użytkownicy nie mogą edytować rekordu. Wykonanie globalnego zwalniania blokad
zwalnia wszystkie takie rekordy w wybranych tabelach rozszerzeń.

### Wspólne elementy

Niektóre aspekty tej strony zostały omówione w osobnych artykułach pomocy:

* [Paski narzędzi](jdocmanual?article=help/common-elements/toolbars).
* [Filtry list](jdocmanual?article=help/common-elements/list-filters).
* [Nagłówki kolumn listy](jdocmanual?article=help/common-elements/list-column-headers).
* [Paginacja listy](jdocmanual?article=help/common-elements/list-pagination).

## Jak uzyskać dostęp

- W menu administratora wybierz **System → Panel konserwacji → Globalne zwalnianie blokad**.

## Zrzut ekranu

![globalne zwalnianie blokad w konserwacji](../../../en/images/maintenance/maintenance-global-check-in/01-check-in-list.png)

## Wskazówki

- Artykuły Joomla są przechowywane w tabeli `#__content` (`#_` jest symbolem zastępczym prefiksu tabeli).
- Przed wykonaniem globalnego zwalniania blokad upewnij się, że nikt nie edytuje żadnych elementów. Podczas globalnego zwalniania blokad *wszystkie* elementy zostają odblokowane, w tym te, które są obecnie edytowane.

*Przetłumaczone przez openai.com*