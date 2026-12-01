<!--
{
    "source": "https://docs.joomla.org/Help4.x:Editors",
    "title": "Edytory: Wprowadzenie",
    "description": " ",
    "author": ""
}
-->

## TinyMCE

TinyMCE jest domyślnym edytorem dla użytkowników zaplecza i witryny. Edytor
umożliwia użytkownikom korzystanie ze znanego interfejsu edytora tekstu podczas
edycji treści.

TinyMCE można skonfigurować za pomocą 3 różnych zestawów przycisków paska
narzędzi. Ustawienie to znajduje się w dodatku Edytor - TinyMCE.

### Paski narzędzi

#### Ustawienie proste

Zestaw paska narzędzi 2 zawiera jeden wiersz przycisków, jak pokazano poniżej. Zestaw ten jest
domyślnie przypisany do grupy użytkowników Public.

![Pasek narzędzi TinyMCE — zestaw 2](../../../pl/images/editors/editors/01-set-2.png)

- Przyciski umożliwiają formatowanie tekstu jako pogrubionego, podkreślonego lub przekreślonego.
- Cofnij i Ponów.
- Lista nieuporządkowana, lista uporządkowana.
- Wklej jako tekst: Podczas kopiowania i wklejania tekstu z innych źródeł,
  takich jak pliki PDF, dokumenty tekstowe lub strony internetowe, zaznaczony tekst
  zawiera informacje o formatowaniu, które nie są potrzebne ani pożądane. Użycie
  opcji „Wklej jako tekst” usunie całe formatowanie tekstu.

#### Ustawienie średnie

Zestaw paska narzędzi 1 zawiera dwa wiersze przycisków, jak pokazano poniżej. Zestaw ten
jest domyślnie przypisany do grup użytkowników Manager i Registered.

![Pasek narzędzi TinyMCE — zestaw 1](../../../pl/images/editors/editors/02-set-1.png)

Ta opcja udostępnia wszystkie przyciski opisane powyżej w sekcji Pasek narzędzi
zestawu 2. Ponadto dostępne są następujące opcje.

#### Średnie: górny wiersz

- Treść CMS: Lista rozwijana umożliwia tworzenie odnośników do artykułu,
  kontaktu, pola, multimediów, menu lub modułu.

Artykuł: Przykład pokazuje, jak łatwo utworzyć odnośnik do dowolnego artykułu w
bieżącej witrynie.

![Okno wyboru odnośnika TinyMCE](../../../pl/images/editors/editors/03-link-button.png)

Aby utworzyć odnośnik do wybranego artykułu:

- Umieść kursor w miejscu artykułu, w którym ma zostać wstawiony tytuł
  odnośnika do artykułu.
- Kliknij przycisk Artykuł, aby otworzyć okno.
- Kliknij tytuł, aby wybrać żądany artykuł w oknie. Możesz użyć wyszukiwania
  i filtrów, aby ułatwić znalezienie żądanego artykułu.
- Odnośnik z tytułem artykułu zostanie wstawiony w bieżącym miejscu kursora.
- W razie potrzeby możesz edytować tekst odnośnika.

W ten sam sposób możesz tworzyć odnośniki do innych elementów, takich jak
multimedia, moduły itd.

Podział strony: Ten przycisk umożliwia wstawienie podziału strony w artykule.
Podział strony umożliwia nawigację między stronami, gdy artykuł jest
wyświetlany w układzie. Jest to przydatne w przypadku długich artykułów. Po
naciśnięciu tego przycisku wyświetlane jest okno, jak pokazano poniżej:

![Formularz podziału strony TinyMCE](../../../pl/images/editors/editors/04-pagebreak-button.png)

- **Tytuł strony**. Wprowadź tytuł wyświetlany dla nowej strony (na
  przykład „Strona 2”).
- **Alias spisu treści**. Opcjonalne pole wyświetlane w spisie treści tej
  strony. W artykule wielostronicowym Joomla wyświetla „spis treści”,
  który umożliwia użytkownikowi wybranie dowolnej strony. Jeśli to pole jest
  puste, zostanie użyty tytuł strony. Jeśli chcesz wyświetlać w spisie treści
  inny tytuł, wprowadź go tutaj.
- **Wstaw podział strony**. Kliknij ten przycisk, aby wstawić podział strony z
  wprowadzonymi danymi. Podział strony zostanie wyświetlony jako szara,
  przerywana linia w poprzek artykułu. Pamiętaj, że podziału strony nie można
  edytować. Jeśli musisz zmienić pole w podziale strony, kliknij artykuł tuż
  za podziałem strony, naciśnij klawisz Backspace, aż podział strony zostanie
  usunięty, a następnie wstaw nowy podział strony z żądanymi informacjami.
- Konfiguracja znajduje się w dodatku Treść - Podział strony.

Czytaj więcej: Ten przycisk wstawia w artykule podział Czytaj więcej. Jest on
wyświetlany jako czerwona, kropkowana linia w poprzek artykułu.

- Jeśli artykuł zawiera podział Czytaj więcej, początkowo zostanie wyświetlony
  tylko tekst przed podziałem, nazywany tekstem wprowadzającym, wraz z
  odnośnikiem Czytaj więcej. Jeśli użytkownik kliknie ten odnośnik,
  wyświetlony zostanie cały artykuł albo tylko jego część znajdująca się za
  odnośnikiem Czytaj więcej. Zależy to od ustawienia parametrów
  tekstu wprowadzającego
  dla artykułu.
- Podział Czytaj więcej pozwala zaoszczędzić miejsce na stronach, wyświetlając
  tylko tekst wprowadzający.
- Jeśli chcesz wstawić podziały w artykule wyświetlanym w układzie artykułu,
  użyj przycisku Podział strony.

Przyciski na liście rozwijanej Treść CMS można wyłączyć w sekcji Dodatki -
editors-xtd.

- Przyciski w lewym górnym rogu umożliwiają formatowanie tekstu jako kursywy. Obok
  znajdują się przyciski wyrównania do lewej, prawej, środka i pełnego.
- Formaty: Wybierz predefiniowane formaty dla nagłówków, elementów w tekście,
  bloków itd.
- Zmniejsz wcięcie (przesuń w lewo) i Zwiększ wcięcie (przesuń w prawo).
- 3 kropki: Pokaż drugi wiersz paska narzędzi.

#### Średni: Drugi wiersz

- Wstaw/edytuj łącze: Aby wstawić lub edytować łącze, zaznacz
  połączony tekst i naciśnij ten przycisk. Zostanie wyświetlone okno
  dialogowe, w którym można wprowadzić szczegóły dotyczące łącza.
- Usuń łącze: Aby usunąć łącze, zaznacz połączony tekst i naciśnij ten
  przycisk.
- Kotwica: Kotwica to zakładka wewnątrz artykułu, która umożliwia
  bezpośrednie utworzenie łącza do danego miejsca w artykule.
- Kod źródłowy: Zostanie wyświetlone okno zawierające kod źródłowy HTML,
  umożliwiające jego edycję.
- Wstaw linię poziomą: Aby wstawić linię poziomą, umieść kursor
  w wybranym miejscu artykułu i kliknij ten przycisk.
- Tabela: Wstaw nową tabelę, Właściwości wiersza tabeli, Właściwości
  komórki tabeli, Wstaw wiersz przed, Wstaw wiersz po, Usuń wiersz,
  Wstaw kolumnę przed, Wstaw kolumnę po, Usuń kolumnę, Podziel scalone
  komórki tabeli, Scal komórki tabeli.
- Indeks dolny, indeks górny, znak specjalny.
- Podgląd tekstu w oknie podręcznym.

#### Zaawansowany zestaw

Zestaw paska narzędzi 0 zapewnia najbardziej rozbudowane opcje edycji,
jak pokazano poniżej. Zestaw ten jest domyślnie przypisany do grup
użytkowników Administrator, Edytor i Superużytkownicy.

![Zestaw danych TinyMCE 0](../../../pl/images/editors/editors/05-set-0.png)

Ta opcja udostępnia wszystkie przyciski opisane powyżej w sekcji Pasek
narzędzi zestawu 1. Ponadto dostępne są następujące opcje.

#### Zaawansowany: Górny wiersz

- Bloki: Akapit, Nagłówki, Wstępnie sformatowany.
- Czcionki: Wybierz żądaną czcionkę.
- Rozmiar czcionki: Wybierz żądany rozmiar czcionki.
- Znajdź i zamień.
- Wstaw/edytuj obraz: Aby wstawić obraz, umieść kursor w wybranym
  miejscu i naciśnij ten przycisk. Zostanie wyświetlone okno dialogowe,
  w którym można wprowadzić źródło, szerokość lub wysokość oraz inne
  informacje dotyczące obrazu.

#### Zaawansowany: Drugi wiersz

- Wybierz kolor tekstu lub kolor tła.
- Pełny ekran.
- Emotikony.
- Wstaw multimedia: Aby wstawić multimedia, umieść kursor w wybranym
  miejscu i naciśnij ten przycisk. Zostanie wyświetlone okno dialogowe,
  w którym można wprowadzić typ, plik lub adres URL oraz inne informacje
  dotyczące multimediów.
- Kierunek od lewej do prawej lub kierunek od prawej do lewej: Te
  przyciski umożliwiają wprowadzanie lub zmianę kierunku tekstu, na
  przykład w przypadku języków czytanych od prawej do lewej.
- Wytnij, Kopiuj, Wklej.
- Pokaż niewidoczne znaki (takie jak końce akapitów).
- Pokaż bloki.
- Spacja nierozdzielająca.
- Cytat blokowy.
- Wstaw szablon.

#### Zaawansowany: Trzeci wiersz

- Wydrukuj tekst artykułu.
- Wstaw/edytuj przykładowy kod.
- Wstaw datę/godzinę.
- Wyczyść formatowanie.

### Dostępność

TinyMCE jest zgodny z czytnikami ekranu, takimi jak
<a href="https://www.freedomscientific.com/products/software/jaws/"
rel="nofollow noreferrer noopener">JAWS</a> i
<a href="https://www.nvaccess.org/"
rel="nofollow noreferrer noopener">NVDA</a>. Można go skutecznie
używać nawet bez korzystania z myszy.

#### Skróty klawiaturowe

| Zadanie                                  | PC                     | macOS                  |
|------------------------------------------|------------------------|------------------------|
| Przejdź do paska menu                   | Alt+F9                 | ⌥+F9                 |
| Przejdź do paska narzędzi               | Alt+F10                | ⌥+F10                |
| Przejdź do ścieżki elementu             | Alt+F11                | ⌥+F11                |
| Zamknij menu/podmenu/okno dialogowe      | Esc                    | esc                    |
| Wróć do obszaru zawartości edytora       | Esc                    | esc                    |
| Nawiguj w lewo/prawo po menu/pasku narzędzi | Tab i klawisze strzałek | Tab i klawisze strzałek |

Więcej informacji:

- <a href="https://www.tiny.cloud/docs/advanced/accessibility/"
  rel="nofollow noreferrer noopener">TinyMCE - Dostępność</a>
- Lista dostępnych
  <a href="https://www.tiny.cloud/docs/advanced/keyboard-shortcuts/"
  rel="nofollow noreferrer noopener">skrótów klawiaturowych</a> (PC, Mac)
  w obszarze treści edytora.

## CodeMirror

„Editor - CodeMirror” został zaprojektowany, aby ułatwić wprowadzanie kodu
HTML w artykule lub opisie. CodeMirror obsługuje wyróżnianie składni
i automatyczne uzupełnianie, jak pokazano na tym zrzucie ekranu.

![formularz edycji codemirror](../../../pl/images/editors/editors/06-codemirror.png)

- Przyciski wyświetlane poniżej okna edycji umożliwiają dostęp do łączy
  do dowolnego elementu witryny.
- CodeMirror oferuje niektóre z tych samych zalet co „Editor -
  None”, ale ułatwia pracę z surowym kodem HTML.
- Konfiguracja jest ustawiana we wtyczce Editor -
  CodeMirror
  .

## Brak

Jeśli dla użytkownika wybrano opcję „Edytor — Brak”, wyświetlany jest prosty edytor tekstu.
Umożliwia on wprowadzanie surowego, niesformatowanego kodu HTML. Możesz użyć
przycisku „Podgląd” na pasku narzędzi, aby sprawdzić, jak zostanie wyświetlony kod HTML.

Pamiętaj, że opcja „Brak” może być przydatna podczas wprowadzania
„szablonowego” lub niestandardowego kodu HTML, na przykład w celu utworzenia łącza PayPal.
TinyMCE automatycznie ponownie formatuje i usuwa część kodu HTML podczas zapisywania pliku.
Może to spowodować nieprawidłowe działanie złożonego kodu HTML.

Jeśli tak się stanie, możesz tymczasowo zmienić edytor na „Brak”
i utworzyć żądaną zawartość. Pamiętaj, że jeśli w przyszłości zechcesz edytować tę zawartość,
musisz zachować ostrożność i zmienić edytor na „Brak”.
W przeciwnym razie, jeśli otworzysz i zapiszesz zawartość w TinyMCE, możesz utracić
niestandardowy kod HTML.

Wtyczka „Edytor — Brak” nie ma konfiguracji.

*Przetłumaczone przez openai.com*