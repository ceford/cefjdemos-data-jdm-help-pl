<!--
{
    "source": "https://docs.joomla.org/Help4.x:Information:_Database",
    "title": "Konserwacja: Baza danych",
    "description": " ",
    "author": ""
}
-->

## Opis

Ta strona sprawdza, czy struktura tabel bazy danych jest aktualna, i próbuje
naprawić znalezione problemy. Podczas standardowej aktualizacji Joomla zmiany
struktury tabel bazy danych (nazywanej również `schematem`) są wykonywane
automatycznie, aby zachować synchronizację wersji bazy danych z wersją Joomla.
Jeśli aktualizacja zostanie wykonana ręcznie lub jeśli jakaś część automatycznej
aktualizacji zakończy się niepowodzeniem, schemat bazy danych może nie zostać
zaktualizowany tak, aby odpowiadał wersji plików programu Joomla.
W takim przypadku strona wyświetli wszystkie wykryte problemy z bazą danych.
Często można je naprawić, wybierając przycisk *Aktualizuj strukturę*.

### Wspólne elementy

Niektóre aspekty tej strony zostały opisane w osobnych artykułach pomocy:

* [Paski narzędzi](jdocmanual?article=help/common-elements/toolbars).
* [Filtry listy](jdocmanual?article=help/common-elements/list-filters).
* [Nagłówki kolumn listy](jdocmanual?article=help/common-elements/list-column-headers).
* [Paginacja listy](jdocmanual?article=help/common-elements/list-pagination).

## Jak uzyskać dostęp

- W menu administratora wybierz **System → Panel konserwacji → Baza danych**.

## Zrzut ekranu

![Baza danych konserwacji](../../../en/images/maintenance/maintenance-database/01-items-list.png)

## Nagłówki kolumn

- **Problemy** W tym miejscu zostaną wymienione wszelkie problemy. Po
  najechaniu kursorem wyświetlana jest podpowiedź zawierająca więcej informacji.
- **Wersja bazy danych** Numer wersji bazy danych.
- **Wersja manifestu** Numer wersji Joomla lub rozszerzenia.
- **Folder** Jeśli rozszerzenie jest dodatkiem, podkatalog katalogu
  `plugins` instalacji Joomla!, w którym znajduje się rozszerzenie.

## Wskazówki

- Jeśli podczas aktualizacji wystąpią problemy, użyj tego sprawdzania bazy danych,
  aby sprawdzić, czy baza danych została poprawnie zaktualizowana.
- Zdecydowanie zaleca się używanie komponentu Aktualizacja Joomla do aktualizacji
  witryny, aby zmiany w bazie danych były wykonywane automatycznie.

*Przetłumaczone przez openai.com*