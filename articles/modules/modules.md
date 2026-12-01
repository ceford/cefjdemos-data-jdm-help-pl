<!--
{
    "source": "https://docs.joomla.org/Help6.x:Modules",
    "title": "Modu\u0142y: wprowadzenie",
    "description": " ",
    "author": ""
}
-->

## Opis

Moduły to lekkie i elastyczne rozszerzenia używane do wyświetlania fragmentów informacji w polach rozmieszczonych wokół komponentu na stronie. Dobrze znanym przykładem jest moduł *Logowanie*. Moduły są przypisywane do poszczególnych pozycji menu, dzięki czemu można zdecydować, czy moduł ma być wyświetlany lub ukrywany w zależności od tego, którą stronę użytkownik aktualnie przegląda.

Niektóre moduły są powiązane z komponentami. Na przykład moduł *Najnowsze wiadomości* jest powiązany z komponentem treści, aby wyświetlać odnośniki do najnowszych artykułów. Moduły nie muszą być powiązane z komponentami. Nie muszą być nawet powiązane z czymkolwiek — mogą zawierać tylko statyczny kod HTML lub tekst.

Może istnieć wiele instancji tego samego modułu. Można na przykład używać jednej instancji modułu *Losowy obraz* na niektórych stronach, a innej instancji na pozostałych stronach, przy czym każda z nich korzysta z innego folderu obrazów, z którego wybiera obrazy.

Listy *Moduły (witryna)* i *Moduły (zaplecze)* pokazują aktualnie zainstalowane moduły w każdym z interfejsów oraz zapewniają dostęp do dodawania nowych modułów i edytowania istniejących.

### Elementy wspólne

Niektóre elementy tej strony zostały omówione w osobnych artykułach pomocy:

* [Paski narzędzi](jdocmanual?article=help/common-elements/toolbars).
* [Filtry list](jdocmanual?article=help/common-elements/list-filters).
* [Nagłówki kolumn list](jdocmanual?article=help/common-elements/list-column-headers).
* [Sortowanie elementów list](jdocmanual?article=help/common-elements/list-ordering).
* [Paginacja list](jdocmanual?article=help/common-elements/list-pagination).
* [Przetwarzanie zbiorcze list](jdocmanual?article=help/common-elements/list-batch-process).

Aby wyświetlić listy zainstalowanych i dostępnych modułów, wybierz jedną z
poniższych opcji:

* [Moduły witryny](jdocmanual?article=help/modules-site/site-modules-site)
* [Moduły zaplecza](jdocmanual?article=help/modules-admin/admin-modules-administrator)

## Jak uzyskać dostęp

- W menu administratora wybierz **Treść → Moduły witryny**. Lub...
- W menu administratora wybierz **Treść → Moduły zaplecza**.

## Filtry list

* **Witryna lub zaplecze** Wybiera moduły witryny lub zaplecza.

## Nagłówki kolumn

Poniżej znajduje się krótka lista nagłówków unikalnych dla list modułów.

- **Pozycja** Pozycja na stronie, w której wyświetlany jest ten moduł.
- **Typ** Nazwa systemowa modułu.
- **Strony** Pozycje menu, na których będzie wyświetlany ten moduł. Ten element
  nie występuje na listach modułów zaplecza.
  - *Wszystkie* Wyświetlany na wszystkich stronach
  - *Brak* Nie jest wyświetlany na żadnej stronie
  - *Wybrane* Wyświetlany tylko na wybranych stronach
  - *Wszystkie oprócz wybranych* Wyświetlany na wszystkich stronach oprócz wybranych
- **Dostęp** Poziom dostępu umożliwiający wyświetlanie tego modułu.
- **Język** Język modułu, domyślnie *Wszystkie*. Ten element nie występuje na
  listach modułów zaplecza.

### Pozycje modułów

Aby wyświetlić pozycje modułów w działającej witrynie, przejdź do **System  → Szablony** i wybierz w pasku narzędzi przycisk **Opcje**. Ustaw opcję *Podgląd pozycji modułów* na włączoną i wybierz *Zapisz*. To ustawienie działa zarówno dla szablonów witryny, jak i zaplecza. Następnie dodaj `?tp=1` na końcu adresu URL, który nie zawiera jeszcze ciągu zapytania, albo `&tp=1` na końcu adresu URL, który już zawiera ciąg zapytania. Strona wyświetli wszystkie dostępne pozycje modułów, także te, do których nie przypisano żadnych modułów. Pozycje są również wyświetlane w formularzu edycji modułu.

## Wskazówki

- Witryny Joomla wymagają co najmniej jednego modułu menu.
- Inne typy modułów (na przykład banery) są opcjonalne.
- Niektóre moduły są powiązane z komponentami. Na przykład każdy moduł menu
  jest powiązany z jednym menu.
- Inne moduły (na przykład okruszki) nie zależą od żadnej innej treści.
- Dozwolone i często stosowane jest wielokrotne występowanie tego samego modułu.

*Przetłumaczone przez openai.com*