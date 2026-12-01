<!--
{
    "source": "https://docs.joomla.org/Help4.x:Articles:_Options",
    "title": "Artyku\u0142y: Opcje",
    "description": " ",
    "author": ""
}
-->

## Opis

Strona *Artykuły: Opcje* służy do ustawiania globalnych wartości domyślnych dla artykułów.
Są one używane, gdy dla opcji w pozycji menu Artykuły wybrano *Użyj globalnych*.
Na przykład, aby wyświetlać *Datę utworzenia* artykułu w pozycjach menu Artykuły,
ustaw tę opcję tutaj na *Pokaż*, a będzie ona wartością domyślną.

### Elementy wspólne

Niektóre aspekty tej strony zostały omówione w osobnych artykułach Pomocy:

* [Paski narzędzi](jdocmanual?article=help/common-elements/toolbars).
* [Karta uprawnień](jdocmanual?article=help/common-elements/edit-permissions).

## Jak uzyskać dostęp

Wybierz przycisk **Opcje** na pasku narzędzi dowolnej strony listy *Artykuły*.

## Zrzut ekranu

![Zrzut ekranu opcji artykułów](../../../pl/images/articles/articles-options/01-articles-tab.png)

## Pola formularza

### Karta Artykuły

Te ustawienia mają zastosowanie do układów artykułów, chyba że zostaną zmienione dla
konkretnej pozycji menu lub artykułu.

- **Wybierz układ** Wybierz wartość domyślną dla pozycji menu Pojedynczy artykuł.
- **Tytuł** Pokaż tytuł artykułu.
- **Tytuły z odnośnikami** Pokaż tytuł jako odnośnik do artykułu.
- **Tekst wprowadzający**
  - **Pokaż** Tekst wprowadzający artykułu będzie wyświetlany w pełnym artykule.
  - **Ukryj** W pełnym artykule będzie wyświetlana tylko część artykułu znajdująca
    się za przerwą Czytaj więcej.
- **Położenie informacji o artykule**
  - **Powyżej** Umieszcza blok informacji o artykule nad tekstem.
  - *Poniżej* Umieszcza blok informacji o artykule pod tekstem.
  - *Podzielone* Dzieli blok informacji o artykule na 2 oddzielne bloki.
    Jeden blok znajduje się nad tekstem, a drugi pod nim.
- **Tytuł informacji o artykule** Wyświetla słowo *Szczegóły* nad blokiem
  informacji o artykule.
- **Kategoria** Pokaż tytuł kategorii artykułu.
  - **Odnośnik do kategorii** Pokaż tytuł jako odnośnik do tej kategorii. Uwaga:
    Za pomocą opcji *Wybierz układ* na karcie Kategoria można ustawić układ blogu
    lub listy.
- **Kategoria nadrzędna** Pokaż tytuł kategorii nadrzędnej artykułu.
  - **Odnośnik do kategorii nadrzędnej** Pokaż tytuł jako odnośnik do tej
    kategorii. Uwaga: Za pomocą opcji *Wybierz układ* na karcie Kategoria można
    ustawić układ blogu lub listy.
- **Powiązania** Pokaż powiązane flagi lub kod języka.
  Tylko w witrynach wielojęzycznych.
  - **Użyj flag graficznych** Wyświetl wybór języka jako flagi graficzne, jeśli
    dla opcji Powiązania ustawiono *Pokaż*.
- **Autor** Pokaż autora artykułu.
  - **Odnośnik do strony kontaktowej autora** Pokaż go jako odnośnik do układu
    Kontakt dla tego autora. Uwaga: Autor musi być skonfigurowany jako kontakt.
    Odnośnik nie będzie również wyświetlany, jeśli dla kontaktu istnieje wartość
    aliasu autora.
- **Data utworzenia** Pokaż datę utworzenia artykułu.
- **Data modyfikacji** Pokaż datę modyfikacji artykułu.
- **Data publikacji** Pokaż datę rozpoczęcia publikacji artykułu.
- **Nawigacja** Pokaż odnośnik nawigacyjny *Poprzedni* lub *Następny*.
- **Odnośnik „Czytaj więcej”** Pokaż odnośnik Czytaj więcej, aby połączyć część
  artykułu przed przerwą Czytaj więcej z pozostałą częścią artykułu.
- **Czytaj więcej z tytułem**
  - *Pokaż* Tytuł artykułu jest częścią odnośnika Czytaj więcej. Odnośnik będzie
    miał format „Czytaj więcej: \[tytuł artykułu\]”.
  - *Ukryj* Odnośnik będzie miał treść „Czytaj więcej”.
- **Limit Czytaj więcej (znaki)** Maksymalna liczba znaków tytułu do uwzględnienia.
  Uwaga: Może to zapobiec nadmiernemu wydłużeniu tekstu Czytaj więcej, jeśli
  artykuł ma bardzo długi tytuł.
- **Tagi** Pokaż tagi dla każdego artykułu.
- **Rejestrowanie odsłon** Rejestruj liczbę wyświetleń artykułu.
- **Odsłony** Pokaż liczbę wyświetleń artykułu przez użytkownika.
- **Odnośniki dla nieuprawnionych**
  - *Tak* Tekst wprowadzający ograniczonych artykułów będzie wyświetlany. Kliknięcie
    odnośnika Czytaj więcej będzie wymagało zalogowania się, aby wyświetlić pełną
    treść artykułu.
  - *Nie* Artykuły, których użytkownik nie ma uprawnień wyświetlać (na podstawie
    poziomu dostępu do artykułu), nie będą wyświetlane.
- **Położenie odnośników**
  - *Powyżej* Odnośniki są wyświetlane nad treścią.
  - *Poniżej* Odnośniki są wyświetlane pod treścią.

### Karta Edytowanie układu

Te opcje kontrolują układ strony edycji artykułu.

![Karta edytowania układu opcji artykułów](../../../pl/images/articles/articles-options/02-editing-layout-tab.png)

- **Zezwalaj na CAPTCHA przy wysyłaniu** Wybierz wtyczkę CAPTCHA,
  która będzie używana w formularzu przesyłania artykułu. Jeśli wybrano
  *Użyj globalnych*, upewnij się, że w Konfiguracji globalnej wybrano
  wtyczkę CAPTCHA.
- **Opcje publikowania** Ukryj kartę Opcje publikowania
  na zapleczu podczas edytowania artykułów. Oznacza to, że użytkownicy
  zaplecza nie będą mogli edytować pól na tej karcie. Tym polom
  zawsze będą przypisywane wartości domyślne.
- **Opcje artykułu** Ukryj kartę Opcje artykułu
  na zapleczu podczas edytowania artykułów. Oznacza to, że użytkownicy
  zaplecza nie będą mogli edytować pól na tej karcie. Tym polom
  zawsze będą przypisywane wartości domyślne.
- **Opcje ekranu edycji** Ukryj kartę Konfiguruj ekran edycji
  podczas edytowania artykułów.
- **Uprawnienia artykułu** Ukryj kartę Uprawnienia
  podczas edytowania artykułów.
- **Wielojęzyczne powiązania** Ukryj kartę Powiązania
  podczas edytowania artykułów.
- **Włącz wersje** Zapisuj historię wersji artykułów i kategorii.
- **Maksymalna liczba wersji** Maksymalna liczba wersji przechowywanych dla
  artykułu lub kategorii. Jeśli artykuł lub kategoria zostanie zapisany, a
  maksymalna liczba wersji zostanie osiągnięta, najstarsza wersja zostanie
  automatycznie usunięta. Jeśli ustawiono wartość „0”, wersje nigdy nie będą
  automatycznie usuwane.
- **Obrazy i odnośniki w witrynie** Ukryj kartę Obrazy i odnośniki na ekranie
  edytora artykułu w witrynie.
- **Obrazy i odnośniki administratora** Ukryj kartę Obrazy i odnośniki
  na zapleczu podczas edytowania artykułów.
- **Docelowe okno adresu URL A** Ustawia domyślną wartość miejsca docelowego
  pierwszego odnośnika w artykule. Dostępne opcje:
  - *Otwórz w oknie nadrzędnym* Otwiera odnośnik w głównym oknie
    przeglądarki, zastępując bieżący artykuł Joomla.
  - *Otwórz w nowym oknie* Otwiera odnośnik w nowym oknie przeglądarki.
  - *Otwórz w wyskakującym oknie* Otwiera odnośnik w wyskakującym oknie
    przeglądarki (bez pełnego zestawu elementów nawigacyjnych).
  - *Modalne* Otwiera odnośnik w modalnym wyskakującym oknie.
- **Docelowe okno adresu URL B** Ustawia domyślną wartość miejsca docelowego
  drugiego odnośnika w artykule. Dostępne są te same opcje co dla adresu URL A.
- **Docelowe okno adresu URL C** Ustawia domyślną wartość miejsca docelowego
  trzeciego odnośnika w artykule. Dostępne są te same opcje co dla adresu URL A.
- **Klasa obrazu wprowadzającego** Ustawia atrybut klasy dla obrazu wprowadzającego
  wybranego w polu Obraz wprowadzający.
- **Klasa obrazu pełnego tekstu** Ustawia atrybut klasy dla obrazu pełnego
  artykułu wybranego w polu Obraz pełnego artykułu.

### Karta Kategoria

Te ustawienia mają zastosowanie do opcji kategorii artykułów, chyba że zostaną
zmienione przez ustawienia poszczególnej kategorii lub menu.

![Karta kategorii opcji artykułów](../../../pl/images/articles/articles-options/03-category-tab.png)

- **Wybierz układ** Wybierz domyślny układ wyświetlany po wybraniu odnośnika
  kategorii.
- **Tytuł kategorii** Pokaż tytuł kategorii.
- **Opis kategorii** Pokaż opis kategorii.
- **Obraz kategorii** Pokaż obraz kategorii.
- **Poziomy podkategorii** Określ, ile poziomów podkategorii ma być
  wyświetlanych.
- **Puste kategorie** Pokaż kategorie, które nie zawierają artykułów
  ani podkategorii.
- **Komunikat o braku artykułów** Pokaż komunikat „W tej kategorii nie ma artykułów”.
- **Nagłówek podkategorii** Pokaż podkategorie jako podnagłówek na stronie.
- **Opisy podkategorii** Pokaż opisy podkategorii.
- **\# artykułów w kategorii** Pokaż liczbę wszystkich artykułów w każdej
  kategorii.
- **Tagi** Pokaż tagi kategorii.

### Karta Kategorie

Te ustawienia mają zastosowanie do opcji kategorii artykułów, chyba że zostaną
zmienione przez ustawienia poszczególnej kategorii lub menu.

![Karta kategorii opcji artykułów](../../../pl/images/articles/articles-options/04-categories-tab.png)

- **Opis kategorii najwyższego poziomu** Pokaż opis kategorii
  najwyższego poziomu.
- **Poziomy podkategorii** Określ, ile poziomów podkategorii ma być
  wyświetlanych.
- **Puste kategorie** Pokaż kategorie, które nie zawierają artykułów
  ani podkategorii.
- **Opisy podkategorii** Pokaż opis podkategorii.
- **\# artykułów w kategorii** Pokaż liczbę wszystkich artykułów w każdej
  kategorii.

### Karta układów blogu/wyróżnionych

Te ustawienia mają zastosowanie do układów blogu lub wyróżnionych artykułów, chyba
 że zostaną zmienione dla określonej pozycji menu.

![Karta układów blogu i wyróżnionych artykułów — opcje artykułów](../../../pl/images/articles/articles-options/05-blog-layouts-tab.png)

- **# Artykułów wiodących** Liczba artykułów wyświetlanych na całej
  szerokości głównego obszaru wyświetlania. „0” oznacza, że żadne artykuły nie będą wyświetlane
  na całej szerokości. Jeśli artykuł zawiera podział „Czytaj więcej...”,
  wyświetlona zostanie tylko część tekstu przed podziałem (tekst wprowadzający).
- **Klasa artykułu wiodącego** Dodaj dowolną klasę CSS, aby dostosować układ.
  Dodaj obramowanie u góry za pomocą klasy boxed. Aby ustawić położenie obrazu,
  użyj na przykład image-left, image-right. Dodaj image-alternate, aby zmienić
  naprzemiennie kolejność obrazów wprowadzających.
- **# Artykułów wprowadzających** Określa liczbę artykułów wyświetlanych
  po artykule wiodącym. Artykuły te będą wyświetlane w liczbie kolumn
  ustawionej poniżej w parametrze Kolumny. Jeśli artykuł zawiera podział
  „Czytaj więcej...”, wyświetlony zostanie tylko tekst przed podziałem (tekst wprowadzający),
  a następnie odnośnik „Czytaj więcej...”. Kolejność wyświetlania artykułów
  określają poniższe parametry Kolejność kategorii i Kolejność artykułów.
- **Klasa artykułu** Dodaj dowolną klasę CSS, aby dostosować styl. Dodaj obramowanie u
  góry za pomocą klasy boxed. Aby ustawić położenie obrazu, użyj na przykład
  image-left, image-right. Dodaj image-alternate, aby zmienić naprzemiennie
  kolejność obrazów wprowadzających.
- **# Kolumn** Liczba kolumn używanych w obszarze artykułów wprowadzających.
  Zwykle jest to wartość od 1 do 3 (w zależności od używanego szablonu).
  Jeśli zostanie użyta wartość 1, artykuły wprowadzające będą wyświetlane na
  całej szerokości obszaru wyświetlania, tak jak artykuły wiodące.
- **Kierunek wielu kolumn** W układach blogu z wieloma kolumnami określa, czy
  artykuły mają być uporządkowane w dół kolumn, czy w poprzek kolumn.
  - *W dół* Umieszcza artykuły kolejno w pierwszej kolumnie, a następnie przechodzi do
    następnej kolumny.
  - *W poprzek* Umieszcza artykuły kolejno w poprzek kolumn, a następnie wraca do
    pierwszej kolumny.
- **# Odnośników** Liczba odnośników wyświetlanych w obszarze odnośników
  strony. Odnośniki te umożliwiają użytkownikowi przejście do dodatkowych artykułów,
  jeśli liczba artykułów przekracza liczbę mieszczącą się na pierwszej stronie
  układu blogu.
- **Uwzględnij podkategorie**
  - *Brak* Wyświetlane będą tylko artykuły z bieżącej kategorii.
  - *Wszystkie* Wyświetlane będą wszystkie artykuły z bieżącej kategorii i wszystkich podkategorii.
  - *1-5* Wyświetlane będą wszystkie artykuły z bieżącej kategorii i podkategorii
    do określonego poziomu włącznie.
- **Połączony obraz wprowadzający** Jeśli wybrano Tak, kliknięcie obrazu wprowadzającego wyświetla
  artykuł.

### Karta układów listy

Te ustawienia mają zastosowanie do opcji układów listy, chyba że zostaną zmienione dla
 określonej pozycji menu lub kategorii.

![Karta układów listy — opcje artykułów](../../../pl/images/articles/articles-options/06-list-layouts-tab.png)

- **Wyświetlanie wyboru** Wyświetla element sterujący Wyświetl \#, który umożliwia użytkownikowi
  wybranie liczby artykułów do wyświetlenia.
- **Pole filtrowania** Wyświetla pole tekstowe w interfejsie witryny, w którym użytkownik może
  filtrować artykuły.Opcje w edycji pozycji menu na zapleczu.
  - *Ukryj* Nie wyświetla pola filtrowania.
  - *Tytuł* Filtruje według tytułu artykułu.
  - *Autor* Filtruje według nazwiska autora.
  - *Odsłony* Filtruje według liczby odsłon artykułu.
  - *Tagi* Filtruje według tagów artykułu.
  - *Miesiąc (opublikowania)* Filtruje według miesiąca opublikowania artykułów.
- **Nagłówki tabeli** Wyświetla nagłówek na liście artykułów w
  interfejsie witryny.
- **Data** Wyświetla datę na liście.
  - *Ukryj* Nie wyświetla żadnej daty.
  - *Utworzenia* Wyświetla datę utworzenia.
  - *Modyfikacji* Wyświetla datę ostatniej modyfikacji.
  - *Opublikowania* Wyświetla datę rozpoczęcia publikowania.
- **Odsłony** Wyświetla liczbę odsłon artykułów.
- **Autor** Wyświetla nazwisko autora.
- **# artykułów na liście** Liczba artykułów wyświetlanych na liście.

### Karta wspólna

Te ustawienia mają zastosowanie do opcji wspólnych w układach Listy, Blogu
i Wyróżnionych, chyba że zostaną zmienione w ustawieniach menu.

![Wspólna karta opcji artykułów](../../../pl/images/articles/articles-options/07-shared-tab.png)

- **Kolejność kategorii**
  - *Brak kolejności* Artykuły są uporządkowane wyłącznie według kolejności artykułów, bez
    uwzględniania kategorii.
  - *Alfabetycznie według tytułu* Kategorie są wyświetlane w kolejności alfabetycznej
    (od A do Z).
  - *Odwrotnie alfabetycznie według tytułu* Kategorie są wyświetlane w odwrotnej
    kolejności alfabetycznej (od Z do A).
  - *Kolejność kategorii* Kategorie są uporządkowane zgodnie z kolejnością wprowadzoną
    w kolumnie Kolejność w sekcji Artykuły: Kategorie.
- **Kolejność artykułów**
  - *Najnowsze najpierw* Artykuły są wyświetlane od najnowszego do najstarszego.
  - *Najstarsze najpierw* Artykuły są wyświetlane od najstarszego do najnowszego.
  - *Alfabetycznie według tytułu* Artykuły są wyświetlane według tytułu w kolejności
    alfabetycznej (od A do Z).
  - *Odwrotnie alfabetycznie według tytułu* Artykuły są wyświetlane według tytułu w
    odwrotnej kolejności alfabetycznej (od Z do A).
  - *Alfabetycznie według autora* Artykuły są wyświetlane według autora w kolejności
    alfabetycznej (od A do Z).
  - *Odwrotnie alfabetycznie według autora* Artykuły są wyświetlane według autora w
    odwrotnej kolejności alfabetycznej (od Z do A).
  - *Najczęściej wyświetlane* Artykuły są wyświetlane według liczby wyświetleń, od
    artykułu z największą liczbą wyświetleń do artykułu z najmniejszą liczbą wyświetleń.
  - *Najrzadziej wyświetlane* Artykuły są wyświetlane według liczby wyświetleń, od
    artykułu z najmniejszą liczbą wyświetleń do artykułu z największą liczbą wyświetleń.
  - *Kolejność* Artykuły są uporządkowane zgodnie z kolejnością wprowadzoną w kolumnie
    Kolejność w sekcji Artykuły.
  - *Odwrotna kolejność* Artykuły są uporządkowane odwrotnie do kolejności wprowadzonej
    w kolumnie Kolejność w sekcji Artykuły.
- **Data sortowania** Data używana podczas sortowania artykułów według daty.
  - *Utworzenia* Używana jest data utworzenia artykułu.
  - *Modyfikacji* Używana jest data modyfikacji artykułu.
  - *Publikacji* Używana jest data rozpoczęcia publikacji artykułu.
- **Paginacja** Paginacja udostępnia u dołu strony odnośniki do stron, które umożliwiają
  użytkownikowi przechodzenie do kolejnych stron. Są one potrzebne, jeśli artykuły nie
  zmieszczą się na jednej stronie.
  - *Ukryj* Odnośniki paginacji nie są wyświetlane. Uwaga: użytkownicy nie będą mogli
    przechodzić do kolejnych stron.
  - *Pokaż* Odnośniki paginacji są wyświetlane w razie potrzeby.
  - *Automatycznie* Odnośniki paginacji są wyświetlane w razie potrzeby.
- **Podsumowanie paginacji** Wyświetla u dołu każdej strony numer bieżącej strony oraz
  łączną liczbę stron (np. „Strona 1 z 2”).
- **Wyróżnione artykuły**
  - *Pokaż* Wyświetla wyróżnione i niewyróżnione artykuły.
  - *Ukryj* Wyświetla tylko niewyróżnione artykuły.
  - *Tylko* Wyświetla tylko wyróżnione artykuły.

### Karta integracji

Te ustawienia określają sposób integracji komponentu Artykuły z innymi
rozszerzeniami.

![Karta integracji opcji artykułów](../../../pl/images/articles/articles-options/08-integration-tab.png)

#### Panel kanałów informacyjnych

- **Odnośnik kanału RSS** Jeśli ustawiono opcję Pokaż, odnośnik kanału zostanie
  wyświetlony jako ikona kanału na pasku adresu większości przeglądarek.
- **Uwzględnij w kanale**
  - *Tekst wprowadzający* W kanale będzie wyświetlany tylko tekst wprowadzający artykułu.
  - *Pełny tekst* W kanale będzie wyświetlany cały tekst artykułu.
- **Odnośnik „Czytaj więcej”** Wyświetla w kanale odnośnik „Czytaj więcej”.

#### Panel routingu

- **Usuń identyfikatory z adresów URL** Usuwa identyfikator artykułu z bazy danych
  z odnośnika.

#### Panel pól niestandardowych

- **Edytuj pola niestandardowe** Umożliwia tworzenie pól niestandardowych.

#### Panel przepływu pracy

- **Włącz przepływ pracy** Umożliwia korzystanie z niestandardowych przepływów pracy
  do zarządzania artykułami.

## Wskazówki

- Początkujący użytkownicy mogą pozostawić tutaj wartości domyślne.
- Doświadczeni użytkownicy mogą zaoszczędzić czas, tworząc tutaj odpowiednie wartości
  domyślne. Nowe pozycje menu i artykuły będą mogły korzystać z wartości domyślnych
  dla większości opcji.
- Wszystkie ustawione tutaj wartości można zastąpić na poziomie pozycji menu, kategorii
  lub artykułu.

*Przetłumaczone przez openai.com*