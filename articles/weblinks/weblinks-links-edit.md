<!--
{
    "source": "https://docs.joomla.org/Help4.x:Components_Weblinks_Links_Edit",
    "title": "\u0141\u0105cze internetowe: edycja",
    "description": " ",
    "author": ""
}
-->

## Opis

Ten formularz służy do dodawania nowego łącza internetowego lub edytowania istniejącego łącza. Pamiętaj,
że przed utworzeniem pierwszego łącza internetowego musisz utworzyć co najmniej jedną kategorię łączy internetowych.

### Wspólne elementy

Niektóre elementy tej strony zostały omówione w osobnych artykułach pomocy:

* [Paski narzędzi](jdocmanual?article=help/common-elements/toolbars).
* [Karta Powiązania](jdocmanual?article=help/common-elements/edit-associations).

## Jak uzyskać dostęp

- Wybierz **Komponenty → Łącza internetowe → Łącza** z menu administratora. Następnie...
- Wybierz przycisk **Nowy** na pasku narzędzi, aby utworzyć nowe łącze. Lub...
- Wybierz tytuł na liście łączy, aby edytować istniejące łącze.

## Zrzut ekranu

![karta edycji łącza internetowego](../../../en/images/weblinks/weblinks-links-edit/01-edit-web-link-tab.png)

## Pola formularza

#### Lewy panel

- **URL** Adres URL łącza internetowego.
- **Opis** Opis elementu. Opisy kategorii, podkategorii i łączy internetowych mogą być wyświetlane na stronach internetowych, w zależności od ustawień parametrów. Te opisy wprowadza się za pomocą tego samego edytora, który jest używany dla artykułów.

### Karta Obrazy

![karta obrazów edycji łącza internetowego](../../../en/images/weblinks/weblinks-links-edit/02-images-tab.png)

- **Pierwszy obraz** Kliknij przycisk Wybierz, aby wybrać obraz wyświetlany wraz z tym elementem w części frontowej.
- **Wyrównanie obrazu** Określa miejsce obrazu względem tekstu na stronie.
- **Tekst alternatywny** Tekst alternatywny używany dla odwiedzających, którzy nie mają dostępu do obrazów. Jeśli tekst podpisu jest dostępny, ten tekst zostanie zastąpiony tekstem podpisu.
- **Podpis** Podpis obrazu.
- **Drugi obraz** Kliknij przycisk Wybierz, aby wybrać obraz wyświetlany wraz z tym elementem w części frontowej.
- **Wyrównanie obrazu** (Użyj globalnego/Prawo/Lewo/Brak). Określa miejsce obrazu względem tekstu na stronie.
- **Tekst alternatywny** Tekst alternatywny używany dla odwiedzających, którzy nie mają dostępu do obrazów. Jeśli tekst podpisu jest dostępny, ten tekst zostanie zastąpiony tekstem podpisu.
- **Podpis** Podpis obrazu.

### Karta Publikowanie

![edycja łącza internetowego — karta publikowania](../../../en/images/weblinks/weblinks-links-edit/03-publishing-tab.png)

- **Rozpoczęcie publikowania** Data i godzina rozpoczęcia publikowania. Użyj
  tego pola, jeśli chcesz wprowadzić treść z wyprzedzeniem, a następnie
  opublikować ją automatycznie w przyszłości.
- **Zakończenie publikowania** Data i godzina zakończenia publikowania. Użyj
  tego pola, jeśli chcesz, aby treść została automatycznie zmieniona na stan
  Nieopublikowana w przyszłości (na przykład, gdy przestanie być aktualna).
- **Data utworzenia** To pole jest domyślnie ustawiane na bieżącą godzinę
  utworzenia artykułu. Możesz wprowadzić inną datę i godzinę lub kliknąć ikonę
  kalendarza, aby znaleźć żądaną datę.
- **Utworzone przez** Nazwa użytkownika Joomla!, który utworzył ten element.
  Domyślnie będzie to aktualnie zalogowany użytkownik. Jeśli chcesz zmienić
  użytkownika, kliknij przycisk Wybierz użytkownika, aby wybrać innego
  użytkownika.
- **Alias autora** To opcjonalne pole umożliwia wprowadzenie aliasu autora
  tego artykułu. Pozwala to wyświetlać inną nazwę autora tego artykułu.
- **Data modyfikacji** (Tylko informacyjnie) Data ostatniej modyfikacji.
- **Zmodyfikowane przez** (Tylko informacyjnie) Nazwa użytkownika, który
  wykonał ostatnią modyfikację.
- **Wersja** (Tylko informacyjnie) Liczba wersji tego elementu.
- **Wyświetlenia** Liczba wyświetleń elementu.
- **ID** Jest to unikalny numer identyfikacyjny tego elementu, automatycznie
  przypisywany przez Joomla!. Służy do wewnętrznej identyfikacji elementu
  i nie można go zmienić. Podczas tworzenia nowego elementu to pole wyświetla
  wartość 0 do momentu zapisania nowego wpisu, kiedy zostanie mu przypisany
  nowy identyfikator.
- **Opis meta** Opcjonalny akapit używany jako opis strony w kodzie HTML.
  Zwykle jest on wyświetlany w wynikach wyszukiwarek. Jeśli zostanie
  wprowadzony, utworzy element meta HTML z atrybutem name o wartości
  „description” i atrybutem content równym wprowadzonej treści.
- **Słowa kluczowe meta** Opcjonalne słowa kluczowe. Należy je wprowadzać,
  oddzielając przecinkami (na przykład „koty, psy, zwierzęta domowe”);
  można używać wielkich lub małych liter. (Na przykład „KOTY” będzie pasować
  do „koty” lub „Koty”).
- **Odwołanie zewnętrzne** Opcjonalne odwołanie używane do łączenia
  z zewnętrznymi źródłami danych. Jeśli zostanie wprowadzone, utworzy element
  meta HTML z atrybutem name o wartości „xreference” i atrybutem content
  równym wprowadzonej treści.
- **Roboty** Instrukcje dla internetowych „robotów” odwiedzających tę stronę.
  - Użyj globalnych: Użyj wartości ustawionej w ustawieniach
    Komponent→Opcje dla tego komponentu.
  - Indeksuj, podążaj: Indeksuj tę stronę i podążaj za linkami na tej stronie.
  - Nie indeksuj, podążaj: Nie indeksuj tej strony, ale nadal podążaj za
    linkami na stronie. Możesz na przykład zastosować tę opcję do strony mapy
    witryny, na której chcesz, aby linki były indeksowane, ale nie chcesz,
    aby ta strona była wyświetlana w wyszukiwarkach.
  - Indeksuj, nie podążaj: Indeksuj tę stronę, ale nie podążaj za żadnymi
    linkami na stronie. Możesz na przykład zastosować tę opcję do kalendarza
    wydarzeń, jeśli chcesz, aby strona była wyświetlana w wyszukiwarkach,
    ale nie chcesz indeksować poszczególnych wydarzeń.
  - Nie indeksuj, nie podążaj: Nie indeksuj tej strony ani nie podążaj za
    żadnymi linkami na stronie.
- **Prawa do treści** Opisz prawa innych osób do korzystania z tej treści.

### Karta Opcje

![edycja łącza internetowego — karta opcji](../../../en/images/weblinks/weblinks-links-edit/04-options-tab.png)

- **Cel** Sposób otwierania łącza. Dostępne opcje:
  - Otwórz w oknie nadrzędnym. Otwórz łącze w bieżącym oknie przeglądarki,
    umożliwiając nawigację przy użyciu przycisków Wstecz i Dalej.
  - Otwórz w nowym oknie. Otwórz łącze w nowym oknie przeglądarki,
    umożliwiając nawigację przy użyciu przycisków Wstecz i Dalej.
  - Otwórz w wyskakującym oknie. Otwórz łącze w wyskakującym oknie.
  - Modalne. Otwórz łącze na ekranie modalnym.
- **Szerokość** Szerokość okna IFrame. Wprowadź liczbę pikseli lub wartość
  procentową (%). Na przykład „550” oznacza 550 pikseli. „75%” oznacza 75%
  szerokości strony.
- **Wysokość** Wysokość okna IFrame. Wprowadź liczbę pikseli lub wartość
  procentową (%). Na przykład „550” oznacza 550 pikseli. „75%” oznacza 75%
  wysokości strony.
- **Zliczaj kliknięcia** Określa, czy śledzić liczbę otwarć tego łącza
  internetowego.

*Przetłumaczone przez openai.com*