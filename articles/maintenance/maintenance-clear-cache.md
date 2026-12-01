<!--
{
    "source": "https://docs.joomla.org/Help4.x:Maintenance:_Clear_Cache",
    "title": "Konserwacja: Wyczy\u015b\u0107 pami\u0119\u0107 podr\u0119czn\u0105",
    "description": " ",
    "author": ""
}
-->

## Opis

Pliki pamięci podręcznej to pliki tymczasowe tworzone w celu poprawy wydajności witryny,
gdy pamięć podręczna jest włączona w ustawieniach globalnej konfiguracji witryny. Pliki pamięci
podręcznej mogą stać się nieaktualne i powodować problemy z renderowaniem, które można rozwiązać,
usuwając *wszystkie* pliki pamięci podręcznej. Po usunięciu witryna może działać nieco wolniej,
dopóki pliki pamięci podręcznej nie zostaną ponownie utworzone podczas korzystania z witryny.

### Wspólne elementy

Niektóre aspekty tej strony zostały opisane w osobnych artykułach pomocy:

* [Paski narzędzi](jdocmanual?article=help/common-elements/toolbars).
* [Filtry list](jdocmanual?article=help/common-elements/list-filters).
* [Nagłówki kolumn listy](jdocmanual?article=help/common-elements/list-column-headers).
* [Paginacja listy](jdocmanual?article=help/common-elements/list-pagination).

## Jak uzyskać dostęp

- W menu administratora wybierz **System → Panel konserwacji → Wyczyść pamięć podręczną**.

## Zrzut ekranu

![Konserwacja: Wyczyść pamięć podręczną](../../../pl/images/maintenance/maintenance-clear-cache/01-cache-list.png)

## Nagłówki kolumn

- **Grupa pamięci podręcznej** Typ elementu przechowywanego w pamięci podręcznej w tym pliku. Jest to
  również nazwa podkatalogu, w którym przechowywany jest ten typ pliku pamięci podręcznej. Pliki pamięci
  podręcznej są przechowywane w katalogu
  `\<path-to-Joomla!\>/cache/\<Cache Group Name\>`.
- **Liczba plików** Liczba plików znajdujących się obecnie w tej grupie pamięci podręcznej.
- **Rozmiar** Łączny rozmiar plików pamięci podręcznej w tej grupie.

## Wskazówki

- Zazwyczaj należy usunąć wszystkie pliki pamięci podręcznej. Aby to zrobić, kliknij
  pole wyboru w nagłówku kolumny, aby zaznaczyć wszystkie pliki, a następnie kliknij
  ikonę Usuń na pasku narzędzi.

*Przetłumaczone przez openai.com*