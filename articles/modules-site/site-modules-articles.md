<!--
{
    "source": "https://docs.joomla.org/Help5.x:Site_Modules:_Articles",
    "title": "Modu\u0142y: Artyku\u0142y",
    "description": " ",
    "author": ""
}
-->

## Opis

Moduł **Artykuły** wyświetla listę artykułów. Jest przeznaczony do zastąpienia
pięciu innych modułów artykułów:

* [Moduły: Artykuły — Zarchiwizowane](jdocmanual?article=help/modules-site/site-modules-articles-archived).
* [Moduły: Artykuły — Kategoria](jdocmanual?article=help/modules-site/site-modules-articles-category).
* [Moduły: Artykuły — Najnowsze](jdocmanual?article=help/modules-site/site-modules-articles-latest).
* [Moduły: Artykuły — Najczęściej czytane](jdocmanual?article=help/modules-site/site-modules-articles-most-read).
* [Moduły: Artykuły — Migawka wiadomości](jdocmanual?article=help/modules-site/site-modules-articles-newsflash).

Opcje modułu **Artykuły** konfiguruje się głównie za pomocą czterech kart:

- Karta *Opcje filtrowania* służy do określania, które artykuły są wyświetlane.
- Karta *Opcje wyświetlania* określa sposób wyświetlania artykułów w module oraz to, które szczegóły są uwzględniane.
- Karta *Opcje sortowania* służy do konfigurowania kolejności artykułów.
- Karta *Opcje grupowania* służy do konfigurowania kolejności artykułów.

**Ważne:** Moduł jest wyświetlany tylko wtedy, gdy istnieje co najmniej jeden pasujący artykuł do wyświetlenia. Jeśli nie ma żadnych artykułów, moduł nie zostanie wyświetlony.

### Wspólne elementy

Niektóre elementy tej strony zostały omówione w osobnych artykułach pomocy:

* [Paski narzędzi](jdocmanual?article=help/common-elements/toolbars).
* [Karta Moduły: Moduły](jdocmanual?article=help/modules/modules-module-tab).
* [Karta Moduły: Przypisanie do pozycji menu](jdocmanual?article=help/modules/modules-menu-assignment-tab).
* [Karta Moduły: Zaawansowane](jdocmanual?article=help/modules/modules-advanced-tab).
* [Karta Uprawnienia](jdocmanual?article=help/common-elements/edit-permissions).

## Jak uzyskać dostęp

- W menu administratora wybierz **Treść → Moduły witryny** lub **System → Panel zarządzania → Moduły witryny**, albo na pulpicie strony głównej wybierz **Panel witryny → Moduły**.
  Następnie...
  - Aby utworzyć nowy moduł: wybierz przycisk **Nowy** z paska narzędzi na liście
    *Moduły*. Następnie...
     - Wybierz moduł **Artykuły**.
  - Aby edytować istniejący moduł: znajdź moduł na liście zainstalowanych modułów
    i wybierz odnośnik z tytułem w kolumnie **Tytuł**.

## Zrzut ekranu

![Formularz modułu Artykuły — karta modułu](../../../pl/images/modules-site/site-modules-articles/01-module-tab.png)

## Pola formularza

### Karta modułu

#### Lewy panel

- **Tryb**
  - *Tryb normalny* konfiguruje moduł tak, aby wyświetlał statyczną listę artykułów.
  - *Tryb dynamiczny* konfiguruje moduł tak, aby wykrywał, czy używany jest widok kategorii, i odpowiednio wyświetlał listę artykułów z tej kategorii. Po wybraniu trybu dynamicznego najlepiej pozostawić moduł ustawiony na wyświetlanie na wszystkich stronach, ponieważ będzie on dynamicznie decydował, czy wyświetlić jakiekolwiek treści.
- **Artykuły do wyświetlenia** Maksymalna liczba wyświetlanych artykułów.
- **Typ filtrowania kategorii** Określa sposób filtrowania artykułów na podstawie kategorii podanych w polu *Kategoria*.
  - *Uwzględniający* Wyświetlane są tylko artykuły z określonych kategorii.
  - *Wykluczający* Artykuły z określonych kategorii są wykluczane.
- **Kategoria** Wyświetla lub wyklucza artykuły z wybranych kategorii. Działa to dodatkowo względem innych parametrów filtrowania.
- **Artykuły z kategorii podrzędnych** Widoczne tylko wtedy, gdy parametr *Wyklucz lub uwzględnij artykuły* jest ustawiony na *Uwzględnij*. Uwzględnia lub wyklucza artykuły z kategorii będących podkategoriami kategorii podanych w polu *Kategoria*.
- **Głębokość kategorii** Widoczne tylko wtedy, gdy parametr *Artykuły z kategorii podrzędnych* jest ustawiony na *Uwzględnij*. Określa liczbę używanych poziomów podkategorii.
- **Wyklucz lub uwzględnij artykuły** Uwzględnia lub wyklucza określone artykuły.
- **Artykuły do uwzględnienia** Widoczne tylko wtedy, gdy parametr *Wyklucz lub uwzględnij artykuły* jest ustawiony na *Uwzględnij*. Jeśli pole jest puste, uwzględniane są wszystkie artykuły — w przeciwnym razie tylko wybrane artykuły.
- **Wyklucz bieżący artykuł** Widoczne tylko wtedy, gdy parametr *Wyklucz lub uwzględnij artykuły* jest ustawiony na *Wyklucz*. Wyklucza lub uwzględnia bieżący artykuł.
- **Artykuły do wykluczenia** Widoczne tylko wtedy, gdy parametr *Wyklucz lub uwzględnij artykuły* jest ustawiony na *Wyklucz*. Określa artykuły, które mają zostać wykluczone z listy.

### Karta opcji wyświetlania

![Karta modułu formularza modułu artykułów](../../../pl/images/modules-site/site-modules-articles/02-display-options-tab.png)

- **Tylko tytuł (listy)** (*Tak/Nie*). Jeśli wybrano *Tak*, lista artykułów składa się wyłącznie z tytułów artykułów, które są połączone z artykułami. Wszystkie pozostałe opcje są ukryte.
- **Układ**
  - *Pionowy* Artykuły są wyświetlane w jednej pionowej kolumnie.
  - *Poziomy* Artykuły są wyświetlane w maksymalnie 1–4 pionowych kolumnach, w zależności od szerokości modułu; szerokość modułu jest określana przez pozycję modułu, układ strony, szablon, szerokość ekranu, szerokość obszaru wyświetlania w przeglądarce i inne czynniki. 
- **Maks. liczba kolumn** Ta opcja jest wyświetlana tylko wtedy, gdy dla opcji Układ ustawiono wartość Poziomy. Określa maksymalną liczbę kolumn w układzie poziomym (*2–4*).
- **Tytuł artykułu** Pokazuje lub ukrywa tytuł artykułu.
- **Poziom nagłówka** Ta opcja jest wyświetlana tylko wtedy, gdy dla opcji *Tytuł artykułu* ustawiono wartość *Pokaż*. Określa poziom nagłówka HTML tytułu artykułu (*h1–h5, brak*). 
- **Łącze tytułu** Ta opcja jest wyświetlana tylko wtedy, gdy dla opcji *Tytuł artykułu* ustawiono wartość *Pokaż*. 
  - *Tak* Tytuł jest hiperłączem do artykułu.
  - *Nie* Tytuł nie jest hiperłączem do artykułu.
- **Autor** Pokazuje lub ukrywa autora artykułu.
- **Kategoria** Pokazuje lub ukrywa kategorię artykułu.
- **Łącze kategorii** Jest wyświetlane tylko wtedy, gdy kategoria jest pokazywana.
  - *Pokaż* Łączy tytuł kategorii z jej stroną.
  - *Ukryj* Pokazuje tytuł kategorii, ale nie tworzy do niego łącza.
- **Data** Pokazuje lub ukrywa datę artykułu.
- **Pole daty** Ta opcja jest wyświetlana tylko wtedy, gdy dla opcji *Data* ustawiono wartość *Pokaż*. Określa, która data artykułu będzie wyświetlana: *Data utworzenia/Data modyfikacji/Data rozpoczęcia publikacji*.
- **Format daty** Ta opcja jest wyświetlana tylko wtedy, gdy dla opcji *Data* ustawiono wartość *Pokaż*. Określa format daty, na przykład Y-m-d H-i-s. Informacje dotyczące formatowania można znaleźć w [podręczniku PHP](https://www.php.net/manual/en/datetime.format.php).
- **Wyświetlenia** Pokazuje lub ukrywa liczbę wyświetleń artykułu.
- **Układ informacji o artykule** Jest wyświetlany tylko wtedy, gdy pokazane jest co najmniej jedno z powyższych pól metadanych (*Autor, Kategoria, Data lub Wyświetlenia*). Określa sposób wyświetlania metadanych artykułu:
  - *Wiele wierszy* Każdy parametr jest wyświetlany w osobnym wierszu.
  - *Jeden wiersz* Parametry są wyświetlane obok siebie w jednym wierszu, który może być zawijany w zależności od ich rozmiaru i szerokości modułu.
- **Tagi** Pokazuje lub ukrywa tagi artykułu.
- **Wywołuj zdarzenia wtyczek** Ustawienie *Tak* powoduje wywołanie dodatkowych zdarzeń wtyczek w celu wyświetlenia dodatkowej treści, takiej jak pola niestandardowe lub informacje o głosowaniu.
- **Tekst wprowadzający** Pokazuje lub ukrywa tekst wprowadzający artykułu. Ilość wyświetlanego tekstu jest kontrolowana przez parametr *Limit tekstu wprowadzającego (znaki)*.
- **Limit tekstu wprowadzającego (znaki)** Ta opcja jest wyświetlana tylko wtedy, gdy dla opcji *Tekst wprowadzający* ustawiono wartość *Pokaż*. Określa liczbę wyświetlanych znaków tekstu wprowadzającego. Jeśli ustawiono wartość 0, wyświetlany jest tekst całego artykułu. 
- **Pokaż obrazy artykułu** Ta opcja jest wyświetlana tylko wtedy, gdy dla opcji *Tekst wprowadzający* ustawiono wartość *Pokaż*, a dla opcji *Limit tekstu wprowadzającego (znaki)* ustawiono zero (co powoduje wyświetlanie pełnego tekstu artykułu). Jeśli ustawiono wartość *Pokaż*, obrazy artykułu są wyświetlane wraz z tekstem.
- **Pokaż obraz wprowadzający/pełny** Wyświetla obraz wprowadzający artykułu, pełny obraz lub nie wyświetla żadnego obrazu nad tytułem i szczegółami artykułu.
- **Łącze „Czytaj więcej”** Pokazuje lub ukrywa łącze „Czytaj więcej” pod szczegółami artykułu.
- **„Czytaj więcej” z tytułem** Ta opcja jest wyświetlana tylko wtedy, gdy dla opcji *Czytaj więcej* ustawiono wartość *Pokaż*. Dodaje tytuł do łącza *Czytaj więcej*.
- **Limit „Czytaj więcej” (znaki)** Ta opcja jest wyświetlana tylko wtedy, gdy dla opcji *„Czytaj więcej” z tytułem* ustawiono wartość *Pokaż*. Określa maksymalną liczbę znaków tytułu wyświetlanego w łączu *Czytaj więcej*.

### Karta opcji filtrowania

![Karta modułu formularza modułu artykułów](../../../pl/images/modules-site/site-modules-articles/03-filtering-options-tab.png)

- **Wyróżnione artykuły**
  - *Pokaż* Umożliwia wyświetlanie wyróżnionych artykułów na liście.
  - *Ukryj* Wyklucza wyróżnione artykuły z listy.
  - *Tylko* Wyświetla na liście wyłącznie wyróżnione artykuły.
- **Zarchiwizowane artykuły** Określa sposób wyświetlania zarchiwizowanych artykułów na liście.
  - *Brak* Wyklucza zarchiwizowane artykuły z listy.
  - *Tylko* Wyświetla na liście wyłącznie zarchiwizowane artykuły.
- **Tagi** Jeśli określono, ogranicza listę wyłącznie do artykułów, które mają co najmniej jeden z określonych tagów.
- **Typ filtrowania według autora** Filtruje listę według autora.
  - *Uwzględniający* Ogranicza listę wyłącznie do artykułów określonych autorów.
  - *Wykluczający* Wyklucza artykuły określonego autora.
  - *Tylko bieżący użytkownik* Wyświetla wyłącznie artykuły, których autorem jest bieżący użytkownik.
- **Autorzy** Lista autorów, których należy uwzględnić lub wykluczyć.
- **Typ filtrowania według aliasu autora** Filtruje listę według aliasu autora.
  - *Uwzględniający* Ogranicza listę wyłącznie do artykułów określonych aliasów autorów.
  - *Wykluczający* Wyklucza artykuły określonych aliasów autorów.
- **Aliasy autorów** Lista aliasów autorów, które należy uwzględnić lub wykluczyć.
- **Filtrowanie według daty** Określa sposób filtrowania artykułów według daty.
  - *Wyłączone* Brak filtrowania według daty.
  - *Zakres dat* Ogranicza listę do artykułów, których daty mieszczą się w określonym zakresie dat.
  - *Data względna* Ogranicza listę do artykułów przypadających w określonej liczbie dni względem bieżącej daty.
- **Pole zakresu dat** Ta opcja pojawia się tylko wtedy, gdy dla opcji *Filtrowanie według daty* wybrano ustawienie *Zakres dat* lub *Data względna*. Określa, której daty artykułu użyć podczas filtrowania według daty (*Data utworzenia/Data modyfikacji/Data rozpoczęcia publikacji*).
- **Początek zakresu dat** Ta opcja pojawia się tylko wtedy, gdy dla opcji *Filtrowanie według daty* wybrano ustawienie *Zakres dat*. Określa datę i godzinę początkową filtra zakresu dat.
- **Do daty** Ta opcja pojawia się tylko wtedy, gdy dla opcji *Filtrowanie według daty* wybrano ustawienie *Zakres dat*. Określa datę i godzinę końcową filtra zakresu dat.
- **Data względna** Ta opcja pojawia się tylko wtedy, gdy dla opcji *Filtrowanie według daty* wybrano ustawienie *Data względna*. Określa liczbę dni względem bieżącej daty, które należy uwzględnić na liście artykułów.

### Karta opcji sortowania

![Karta modułu formularza modułu artykułów](../../../pl/images/modules-site/site-modules-articles/04-ordering-options-tab.png)

- **Pole artykułu, według którego sortować**
  - *Kolejność artykułów* Kolejność, w jakiej artykuły są ręcznie rozmieszczane na ekranie administracyjnym *Treść > Artykuły*.
  - *Kolejność wyróżnionych artykułów* Kolejność, w jakiej wyróżnione artykuły są rozmieszczane na ekranie administracyjnym *Treść > Wyróżnione artykuły*.
  - *Wyświetlenia* Sortowanie według liczby wyświetleń strony (wyświetleń).
  - *Tytuł* Sortowanie według tytułu artykułu.
  - *ID* Sortowanie według numeru ID artykułu.
  - *Alias* Alias nawigacyjny artykułu.
  - *Data utworzenia/Data modyfikacji/Data rozpoczęcia publikacji/Data zakończenia publikacji* Sortowanie według daty artykułu.
  - *Losowo* Losowa kolejność przy każdym otwarciu lub odświeżeniu strony. Opcja *Kierunek sortowania* jest ignorowana.

### Karta opcji grupowania

![Karta modułu formularza modułu artykułów](../../../pl/images/modules-site/site-modules-articles/05-grouping-options-tab.png)

*Pole grupowania według daty* i *Format wyświetlania miesiąca i roku* są widoczne tylko wtedy, gdy wybrano grupowanie związane z datą.

- **Grupowanie artykułów**
  - *Brak* Brak grupowania.
  - *Rok* Wyświetla rok jako nagłówki.
  - *Miesiąc i rok* Wyświetla miesiąc i rok jako nagłówki.
  - *Autor* Wyświetla *Alias autora* lub *Autora* jako nagłówki.
  - *Kategoria* Kategorie są wyświetlane jako nagłówki.
  - *Tagi* Tagi są wyświetlane jako nagłówki. Artykuły z wieloma tagami są wyświetlane pod wieloma nagłówkami.
- **Pole grupowania według daty** Wyświetlane tylko wtedy, gdy wybrano *Rok* lub *Miesiąc i rok*. Data artykułu, według której należy grupować (*Data utworzenia/Data modyfikacji/Data rozpoczęcia publikacji*).
- **Format wyświetlania miesiąca i roku** Wyświetlany tylko wtedy, gdy wybrano *Rok* lub *Miesiąc i rok*. Określa sposób wyświetlania nagłówka miesiąca i roku. Informacje dotyczące formatowania można znaleźć w [podręczniku PHP](https://www.php.net/manual/en/datetime.format.php).
- **Kierunek grupowania** Określa sposób sortowania nagłówków grup (*Rosnąco/Malejąco*).

## Zrzut ekranu strony frontowej

*Obrazy przykładowej strony frontowej uzyskano za pomocą szablonu Cassiopeia.*

Moduł artykułów na prawym pasku bocznym, pokazujący wyłącznie tytuły.

![Zrzut ekranu strony z modułem pokazującym wyłącznie tytuły artykułów](../../../en/images/modules-site/site-modules-articles/06-site-titles.png)

Moduł artykułów na prawym pasku bocznym, pokazujący tytuł, autora i datę.

![Zrzut ekranu strony z modułem pokazującym tytuły artykułów, autora i datę](../../../en/images/modules-site/site-modules-articles/07-title-author-date.png)

Moduł artykułów w głównym górnym położeniu, pokazujący tekst wprowadzający i obraz oraz przycisk *Czytaj więcej*.

![Zrzut ekranu strony z modułem w górnym położeniu i przyciskiem „Czytaj więcej”](../../../en/images/modules-site/site-modules-articles/08-top-text-image-readmore.png)

Moduł artykułów w głównym górnym położeniu, skonfigurowany z układem poziomym, pokazujący tekst wprowadzający i obraz oraz przycisk *Czytaj więcej*.

![Zrzut ekranu strony z modułem zawierającym tekst wprowadzający artykułu, obraz i przycisk „Czytaj więcej”](../../../en/images/modules-site/site-modules-articles/09-text-image-readmore.png)

## Przykłady konfiguracji

Moduł artykułów wyświetla listę artykułów w różnych formatach i układach. Został zaprojektowany z myślą o utworzeniu jednego, wysoce konfigurowalnego modułu, który może zastąpić ograniczoną funkcjonalność pięciu oddzielnych modułów artykułów. Ta sekcja zawiera proste przykłady konfiguracji modułu dla każdej z tych ról.

## Artykuły — zarchiwizowane

Moduł *Artykuły — zarchiwizowane* wyświetla listę nagłówków zawierających miesiąc i rok dla miesięcy, w których znajdują się zarchiwizowane artykuły. Nagłówek jest odsyłaczem do widoku zarchiwizowanych artykułów, w którym wyświetlane są poszczególne artykuły. Moduł *Artykuły* można skonfigurować tak, aby uzyskać podobny rezultat.

**Ustawienia konfiguracji**

| Karta             | Parametr          | Ustawienie |
|-------------------|--------------------|---------|
| Opcje wyświetlania   | Tylko tytuł (listy) | Tak     |
| Opcje filtrowania | Zarchiwizowane artykuły  | Tylko    |
| Opcje grupowania  | Grupowanie artykułów   | Miesiąc i rok |
| Opcje grupowania  | Format wyświetlania miesiąca i roku | F, Y |

![Porównanie zarchiwizowanych artykułów przy użyciu każdej z metod](../../../en/images/modules-site/site-modules-articles/10-config-archived.png)

<big>*Uwagi*</big>

Moduł *Artykuły — zarchiwizowane* wyświetla pojedynczy odsyłacz do strony zarchiwizowanych artykułów, na której wyświetlana jest lista zarchiwizowanych artykułów wraz z możliwością dostosowania daty archiwum. Moduł *Artykuły* wyświetla listę artykułów bezpośrednio — grupowanie według miesiąca i roku jest opcjonalne. Listę można precyzyjnie filtrować za pomocą wielu dostępnych elementów sterujących, a także dostępny jest szeroki zakres opcji wyświetlania dodatkowych szczegółów artykułów. 

## Artykuły — kategoria

Moduł *Artykuły — kategoria* wyświetla listę odsyłaczy do artykułów należących do określonej kategorii.

**Ustawienia konfiguracji**

| Karta             | Parametr          | Ustawienie |
|-----------------|--------------------|----|
| Moduł          | Kategoria           | [określ żądaną kategorię i podkategorie]|
| Opcje wyświetlania | Tylko tytuł (listy) | Tak |

![Porównanie artykułów według kategorii przy użyciu każdej z metod](../../../en/images/modules-site/site-modules-articles/11-config-category.png)

## Artykuły — najnowsze

Moduł *Artykuły — najnowsze* wyświetla listę odsyłaczy do najnowszych artykułów.

**Ustawienia konfiguracji**

| Karta              | Parametr          | Ustawienie |
|------------------|--------------------|----|
| Opcje wyświetlania  | Tylko tytuł (listy) | Tak |
| Opcje sortowania | Pole artykułu, według którego sortować | Data rozpoczęcia publikacji|
| Opcje sortowania | Kierunek sortowania | Malejąco |

![Porównanie najnowszych artykułów przy użyciu każdej z metod](../../../en/images/modules-site/site-modules-articles/12-config-latest.png)

<big>*Uwagi*</big>

Moduł *Artykuły* nie oferuje sortowania *Dotknięte*, dostępnego w module *Artykuły — najnowsze*, ale zawiera szereg opcji sortowania, których nie ma w module *Artykuły — najnowsze*. 

## Artykuły — najczęściej czytane

Moduł *Artykuły — najczęściej czytane* wyświetla listę odsyłaczy do artykułów z największą liczbą wyświetleń.

**Ustawienia konfiguracji**

| Karta              | Parametr          | Ustawienie |
|------------------|--------------------|----|
| Opcje wyświetlania  | Tylko tytuł (listy) | Tak |
| Opcje sortowania | Pole artykułu, według którego sortować | Wyświetlenia |
| Opcje sortowania | Kierunek sortowania | Malejąco |

![Porównanie najczęściej czytanych artykułów przy użyciu każdej z metod](../../../en/images/modules-site/site-modules-articles/13-config-most-read.png)

## Artykuły — Newsflash

Moduł *Artykuły — Newsflash* wyświetla tekst jednego lub większej liczby artykułów. Domyślnie wyświetlany jest tylko tekst artykułu; można go jednak skonfigurować tak, aby wyświetlał tytuł, obrazy, odnośniki „Czytaj więcej” i inne elementy. W tym miejscu skonfigurowano go tak, aby wyświetlał tytuł tytuł i tekst wielu artykułów. W tym przykładzie moduł *Artykuły* skonfigurowano tak, aby odtwarzał to podstawowe działanie.

**Ustawienia konfiguracji**

| Karta              | Parametr          | Ustawienie |
|------------------|--------------------|----|
| Opcje sortowania | Pole artykułu, według którego sortować | Data rozpoczęcia publikacji |
| Opcje sortowania | Kierunek sortowania | Malejąco |
| Opcje wyświetlania  | Tylko tytuł (listy) | Nie |
| Opcje wyświetlania  | Odnośnik tytułu         | Nie |
| Opcje wyświetlania  | Tekst wprowadzający          | Pokaż |
| Opcje wyświetlania  | Limit tekstu wprowadzającego (znaki) | 0 (dla tekstu bez ograniczeń) |

![Porównanie wyświetlania aktualności artykułów przy użyciu każdej metody](../../../en/images/modules-site/site-modules-articles/14-config-news-flash.png)

*Przetłumaczone przez openai.com*