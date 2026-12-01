<!--
{
    "source": "https://docs.joomla.org/Help4.x:Smart_Search:_Indexed_Content",
    "title": "Inteligentne wyszukiwanie: zindeksowana zawarto\u015b\u0107",
    "description": " ",
    "author": ""
}
-->

## Opis

Strona *Inteligentne wyszukiwanie: zindeksowana zawartość* wyświetla listę wszystkich elementów zawartości, 
które zostały zindeksowane w ramach inteligentnego wyszukiwania.

### Elementy wspólne

Niektóre elementy tej strony zostały opisane w osobnych artykułach pomocy:

* [Paski narzędzi](jdocmanual?article=help/common-elements/toolbars).
* [Filtry listy](jdocmanual?article=help/common-elements/list-filters).
* [Nagłówki kolumn listy](jdocmanual?article=help/common-elements/list-column-headers).
* [Sortowanie elementów listy](jdocmanual?article=help/common-elements/list-ordering).
* [Paginacja listy](jdocmanual?article=help/common-elements/list-pagination).

### Samouczek

* Jeśli dopiero zaczynasz korzystać z inteligentnego wyszukiwania, przeczytaj 
  [krótki przewodnik po inteligentnym wyszukiwaniu](https://docs.joomla.org/Smart_Search_quickstart_guide).

## Jak uzyskać dostęp

- W menu administratora wybierz **Komponenty → Inteligentne wyszukiwanie → Indeks**.

## Zrzut ekranu

![zindeksowana zawartość inteligentnego wyszukiwania](../../../pl/images/smart-search/smart-search-indexed-content/01-indexed-content.png)

## Tworzenie indeksu

Wybierz przycisk **Indeks** na pasku narzędzi. Spowoduje to otwarcie okna wyświetlającego
postęp operacji indeksowania. Operacja indeksowania może potrwać pewien
czas, zależnie od liczby elementów zawartości witryny oraz
liczby słów i fraz wyszukiwania zawartych w każdym elemencie zawartości. Pasek
postępu wskaże, jaka część procesu indeksowania została dotychczas
ukończona. Nie zamykaj tego okna do czasu ukończenia indeksowania. W witrynach z dużą
ilością zawartości może to potrwać długo (kilkadziesiąt minut).

Indeksator należy uruchomić po dodaniu do witryny nowej zawartości,
o której funkcja inteligentnego wyszukiwania nie dowiaduje się automatycznie. Na przykład
dotyczy to importowania nowej zawartości w partiach, gdy importer nie uruchamia automatycznie
inteligentnego wyszukiwania w celu zindeksowania każdego nowego elementu zawartości. UWAGA: Indeksator
inteligentnego wyszukiwania można również uruchomić z interfejsu wiersza poleceń (CLI),
jeśli jest to wymagane. Zobacz sekcję Konfigurowanie automatycznego indeksowania inteligentnego wyszukiwania.

## Pasek narzędzi

- **Indeks** Uruchamia indeksator inteligentnego wyszukiwania. Pojawi się małe okno podręczne
  z paskiem postępu, który będzie się przesuwał w miarę przetwarzania zawartości witryny
  przez proces indeksowania. 
- **Działania** Zaznacz pole wyboru, aby aktywować listę rozwijaną.
  - **Opublikuj** Udostępnia wybrane elementy odwiedzającym witrynę.
  - **Wycofaj publikację** Ukrywa wybrane elementy przed odwiedzającymi
    witrynę.
- **Usuń** Usuwa wybrane elementy zawartości. Działa w przypadku wybrania jednego lub
  wielu elementów zawartości. Usunięcie elementu zawartości z inteligentnego
  wyszukiwania usuwa go tylko z indeksu i nie wpływa na sam element
  zawartości.
- **Konserwacja**
  - **Optymalizuj**
  - **Wyczyść indeks** Czyści indeks inteligentnego wyszukiwania, opróżniając wszystkie tabele indeksu. Aby kontynuować korzystanie z inteligentnego wyszukiwania, po wyczyszczeniu wybierz przycisk Indeks na pasku narzędzi. OSTRZEŻENIE: Wyczyszczenie indeksu powoduje również opróżnienie
    filtrów zawartości. Po cyklu czyszczenia indeksu należy je ponownie wprowadzić ręcznie.
- **Statystyki** Wyświetla podstawowe statystyki dotyczące inteligentnego wyszukiwania.

## Wskazówki

- Jeśli po uruchomieniu indeksatora pojawi się błąd *undefined null*, sprawdź
  uprawnienia do katalogu Joomla `/logs`. Serwer internetowy musi mieć
  uprawnienia zapisu do tego katalogu, aby indeksator działał.
- Jeśli lista jest pusta, upewnij się, że dodatek inteligentnego wyszukiwania został włączony.

*Przetłumaczone przez openai.com*