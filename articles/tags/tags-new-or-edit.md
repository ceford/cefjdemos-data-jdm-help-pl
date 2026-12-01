<!--
{
    "source": "https://docs.joomla.org/Help4.x:Tags:_New_or_Edit",
    "title": "Tagi: nowe lub edycja",
    "description": " ",
    "author": ""
}
-->

## Opis

Strona *Tagi: nowe lub edycja* służy do dodawania lub edytowania tagów, które mogą być używane do 
wyświetlania zawartości witryny według nazwy tagu.

### Wspólne elementy

Niektóre aspekty tej strony zostały opisane w osobnych artykułach pomocy:

* [Paski narzędzi](jdocmanual?article=help/common-elements/toolbars).

## Jak uzyskać dostęp

- Wybierz **Komponenty → Tagi** w menu administratora. Następnie
  - Wybierz przycisk **„Nowy”** na pasku narzędzi, aby utworzyć nowy tag.
  - Wybierz tytuł tagu z kolumny **Tytuł** na liście, aby edytować
    istniejący tag.

## Zrzut ekranu

![karta szczegółów edycji tagu](../../../pl/images/tags/tags-new-or-edit/01-details-tab.png)

## Pola formularza

- **Tytuł** Nazwa tego elementu. To pole jest wymagane.
- **Alias** Wewnętrzna nazwa elementu. Zwykle można pozostawić to pole
  puste, a Joomla wypełni je domyślną wartością na podstawie tytułu, zapisanego małymi literami i
  z myślnikami zamiast spacji.

### Karta Szczegóły tagu

#### Lewy panel

- **Opis** Określ przeznaczenie tego tagu.

#### Prawy panel

- **Nadrzędny** Element (kategoria, pozycja menu itd.), który jest
  nadrzędny wobec edytowanego elementu.
- **Status** Status publikacji elementu.
- **Dostęp** Poziom dostępu do wyświetlania tego elementu.
- **Język** Język elementu.
- **Uwaga** To pole jest zwykle przeznaczone do użytku administratora witryny (na
  przykład do udokumentowania informacji o tym elemencie) i nie jest wyświetlane w interfejsie
  witryny.
- **Uwaga dotycząca wersji** Opcjonalne pole służące do identyfikacji tej wersji elementu
  w oknie historii wersji
  elementu.

### Karta Opcje

![karta opcji edycji tagu](../../../pl/images/tags/tags-new-or-edit/02-options-tab.png)

#### Panel Opcje

- **Układ** Użyj układu z dostarczonego widoku komponentu lub nadpisania
  w szablonach.
- **Klasa CSS odnośnika tagu** Dodaj określone klasy CSS do odnośnika tagu.
  Jeśli pole jest puste, domyślny układ tagu doda *label label-info*.

#### Panele Obrazy

- **Obraz zajawki** Obraz, który będzie wyświetlany jako część listy.
- **Wyrównanie** Atrybut wyrównania obrazu.
- **Tekst alternatywny** Tekst alternatywny obrazu.
- **Podpis** Podpis obrazu.
- **Pełny obraz** Obraz, który będzie wyświetlany w widoku pojedynczego tagu.

### Karta Publikowanie

![karta publikowania edycji tagu](../../../pl/images/tags/tags-new-or-edit/03-publishing-tab.png)

#### Panel Publikowanie

- **Data utworzenia** Data utworzenia elementu (artykułu, kategorii itp.).
- **Utworzony przez** Nazwa użytkownika Joomla, który utworzył ten element. Domyślnie jest to
  aktualnie zalogowany użytkownik. Aby zmienić tę wartość na innego użytkownika, kliknij przycisk Wybierz użytkownika i wybierz
  innego użytkownika.
- **Alias autora** To opcjonalne pole umożliwia wprowadzenie aliasu
  autora tego artykułu. Pozwala to wyświetlić inną nazwę autora dla tego artykułu.
- **Data modyfikacji** Data ostatniej modyfikacji.
- **Zmodyfikowany przez** Nazwa użytkownika, który wykonał ostatnią modyfikację.
- **Wersja** ...
- **Odsłony** Liczba wyświetleń elementu.
- **ID** Jest to unikatowy numer identyfikacyjny tego elementu, przypisywany
  automatycznie przez Joomla. Służy do wewnętrznej identyfikacji elementu
  i nie można go zmienić. Podczas tworzenia nowego elementu to
  pole wyświetla wartość „0” do momentu zapisania nowego wpisu; wtedy zostaje mu przypisany nowy
  identyfikator ID.

#### Panel metadanych

- **Opis meta** Opcjonalny akapit, który zostanie użyty jako
  opis strony w wynikach HTML. Zwykle będzie wyświetlany
  w wynikach wyszukiwarek. Jeśli zostanie wprowadzony, zostanie utworzony
  element meta HTML z atrybutem name o wartości `<description>` i
  atrybutem content równym wprowadzonemu tekstowi.
- **Słowa kluczowe** Opcjonalne pole na słowa kluczowe. Należy je wprowadzać,
  oddzielając przecinkami (na przykład: koty, psy, zwierzęta), i można je wpisywać
  wielkimi lub małymi literami. (Na przykład: *KOTY* będzie pasować do *koty* lub
  *Koty*). Słowa kluczowe mogą być używane na kilka sposobów:
  1.  Aby pomóc wyszukiwarkom i innym systemom sklasyfikować zawartość
      artykułu.
  2.  W połączeniu z tagami banerów, aby wyświetlać określone banery na podstawie
      zawartości artykułu. Załóżmy na przykład, że masz jeden baner
      z reklamą produktów dla psów i drugi baner z reklamą produktów dla kotów.
      Możesz wyświetlać baner dla psów, gdy użytkownik przegląda
      artykuł dotyczący psów, oraz baner dla kotów w przypadku artykułu
      dotyczącego kotów. Aby to zrobić, należy:
      - Dodać słowa kluczowe „pies” i „kot” do odpowiednich artykułów.
      - Dodać tagi „pies” i „kot” do odpowiednich banerów w sekcji
        Banery: Edytuj.
      - Ustawić parametr modułu banerów „Wyszukuj według tagów” na „Tak” na
        liście Moduły witryny: Banery.
  3.  Tylko w przypadku artykułów, w połączeniu z modułem Artykuły — powiązane,
      aby wyświetlać artykuły, które mają co najmniej jedno wspólne słowo kluczowe.
      Na przykład, jeśli wyświetlany bieżący artykuł ma słowa kluczowe „koty,
      psy, małpy”, w module „Artykuły — powiązane” zostaną wyświetlone wszystkie
      inne artykuły zawierające co najmniej jedno z tych słów kluczowych.
- **Autor** Opcjonalne pole na imię i nazwisko autora w metadanych. Jeśli
  zostanie wprowadzone, zostanie utworzony element meta HTML z atrybutem name
  o wartości „author” i atrybutem content zawierającym wprowadzony tekst.
- **Roboty** Instrukcje dla internetowych „robotów” odwiedzających tę
  stronę.
  - *index, follow* Zindeksuj tę stronę i podążaj za linkami na tej stronie.
  - *noindex, follow* Nie indeksuj tej strony, ale nadal podążaj za
    linkami na stronie. Można tak postąpić na przykład w przypadku strony
    mapy witryny, na której chcesz, aby linki były indeksowane, ale nie chcesz,
    aby ta strona była wyświetlana w wyszukiwarkach.
  - *index, nofollow* Zindeksuj tę stronę, ale nie podążaj za żadnymi linkami
    na stronie. Można tak postąpić na przykład w przypadku kalendarza wydarzeń,
    gdy chcesz, aby strona była wyświetlana w wyszukiwarkach, ale nie chcesz
    indeksować każdego wydarzenia.
  - *noindex, nofollow* Nie indeksuj tej strony ani nie podążaj za żadnymi linkami
    na stronie.
  - *Użyj globalnych* Ustawiane w Konfiguracja globalna: Ustawienia metadanych.

*Przetłumaczone przez openai.com*