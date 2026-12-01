<!--
{
    "source": "https://docs.joomla.org/Help4.x:Smart_Search:_Content_Maps",
    "title": "Inteligentne wyszukiwanie: mapy tre\u015bci",
    "description": " ",
    "author": ""
}
-->

## Opis

Strona *Inteligentne wyszukiwanie: mapy treści* pokazuje mapy treści znajdujące się obecnie w indeksie inteligentnego wyszukiwania. Mapy treści umożliwiają powiązanie zaindeksowanych treści (artykułów itp.) z powiązanymi informacjami meta, takimi jak kategoria, w której się znajdują. Każdy element treści zaindeksowany przez inteligentne wyszukiwanie jest dodawany do jednej lub większej liczby map treści, których można używać jako filtrów podczas przeszukiwania indeksu.

Mapy treści są podzielone na dwie części:

- Grupa map: Są to nadrzędne kontenery określonego typu informacji. Na przykład grupa map może mieć nazwę *Typ*, *Kategoria*, *Wydarzenie*, *Język* lub *Autor*.
- Mapa treści: Mapy treści zawierają rzeczywiste wartości informacji meta w danej grupie map. Mapy treści to na przykład nazwy kategorii lub autorów.

Grupy map i mapy treści tworzą panel wyszukiwania zaawansowanego dostępny w interfejsie witryny. Dla każdej grupy map może istnieć lista rozwijana, a mapy treści są dodawane jako wartości do odpowiedniej listy. Bardziej zaawansowani twórcy witryn mogą zastąpić domyślne układy i używać list wielokrotnego wyboru lub pól wyboru.

Należy pamiętać, że grupy map i mapy treści z różnych typów treści są scalane w jedną listę. Artykuł Joomla w kategorii o nazwie *Aktualności* oraz kanał informacyjny lub kontakt w kategorii o tej samej nazwie są mapowane do tej samej mapy treści w tej samej grupie map. Przypomina to nieco oznaczanie różnych typów treści tą samą etykietą. Dzięki temu odwiedzający witrynę nie musi wiedzieć, w jaki sposób sklasyfikowano treści, aby ustawić właściwe filtry i je znaleźć.

Ekran map treści pokazuje wszystkie grupy map w indeksie inteligentnego wyszukiwania wraz z liczbą wskazującą liczbę map treści w danej grupie map oraz elementów w ramach mapy treści. Kliknięcie liczby grupy map pozwala wyświetlić mapy treści należące do tej grupy map wraz z liczbą elementów treści należących do każdej mapy treści. Element treści może należeć do wielu map treści w ramach grupy map, a także do wielu grup map.

### Typowe elementy

Niektóre elementy tej strony zostały omówione w oddzielnych artykułach pomocy:

* [Paski narzędzi](jdocmanual?article=help/common-elements/toolbars).
* [Filtry listy](jdocmanual?article=help/common-elements/list-filters).
* [Nagłówki kolumn listy](jdocmanual?article=help/common-elements/list-column-headers).
* [Sortowanie elementów listy](jdocmanual?article=help/common-elements/list-ordering).
* [Paginacja listy](jdocmanual?article=help/common-elements/list-pagination).

### Samouczek

* Jeśli dopiero zaczynasz korzystać z inteligentnego wyszukiwania, przeczytaj [krótki przewodnik po inteligentnym wyszukiwaniu](https://docs.joomla.org/Smart_Search_quickstart_guide).

## Jak uzyskać dostęp

- W menu administratora wybierz **Komponenty → Inteligentne wyszukiwanie → Mapy treści**.

## Zrzut ekranu

![mapy treści inteligentnego wyszukiwania](../../../pl/images/smart-search/smart-search-content-maps/01-content-maps.png)

## Nagłówki kolumn

- **Stan** Stan elementu treści w inteligentnym wyszukiwaniu. Zmiana stanu wpływa wyłącznie na to, czy element treści jest dostępny w wynikach wyszukiwania, i nie wpływa na sam element treści.
- **Tytuł** Tytuł grupy map lub mapy treści.
- **Mapy** Liczba map w grupie map. Wybranie liczby wyświetli mapy znajdujące się w grupie map.
- **Opublikowana zaindeksowana treść** Liczba opublikowanych elementów treści w grupie map. Wybranie liczby wyświetli opublikowane elementy treści znajdujące się w grupie map.
- **Nieopublikowana zaindeksowana treść** Liczba nieopublikowanych elementów treści w grupie map. Wybranie liczby wyświetli nieopublikowane elementy treści znajdujące się w grupie map.

## Pasek narzędzi

- **Działania** Wyświetla listę działań dla wybranych elementów. Zaznacz co najmniej jedno pole wyboru elementu, aby aktywować listę.
  - **Opublikuj**. Udostępnia wybrane grupy map lub mapy treści odwiedzającym witrynę.
  - **Wycofaj publikację.** Ukrywa wybrane grupy map lub mapy treści przed odwiedzającymi witrynę. Nieopublikowana grupa map nie będzie wyświetlana jako lista wyboru w interfejsie witryny. Nieopublikowana mapa treści nie pojawi się na liście wyboru dla grupy map, w której występuje. Ponowne indeksowanie nie zmienia stanu publikacji grup map ani map treści.
- **Usuń** Usuwa wybrane grupy map lub mapy treści. Działa po wybraniu jednej lub wielu grup map albo map treści. Usunięte grupy map lub mapy treści można odzyskać, ponownie uruchamiając indeksator inteligentnego wyszukiwania.
- **Statystyki** Wyświetla podstawowe statystyki dotyczące inteligentnego wyszukiwania.

*Przetłumaczone przez openai.com*