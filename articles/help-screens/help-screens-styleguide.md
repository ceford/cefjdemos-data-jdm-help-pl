<!--
{
    "source": "https://docs.joomla.org/Help4.x:Help_screens_styleguide",
    "title": "Przewodnik stylu ekran\u00f3w pomocy",
    "description": " ",
    "author": ""
}
-->

<div class="alert alert-warning">
Ten przewodnik stylu dotyczy instalacji Joomla MediaWiki (docs.joomla.org).
</div>

To jest praca w toku i należy używać tego dokumentu jako wytycznych
podczas tworzenia ekranów pomocy dla **Joomla 3.x**. Ekrany pomocy
znajdujące się w Wiki dokumentacji Joomla! są używane przez każdą
instalację Joomla!, która korzysta z domyślnego systemu pomocy.
Przestrzeganie tego przewodnika stylu pozwoli projektowi Joomla!
zapewnić spójność ekranów pomocy, ułatwiając nawigację.

Jeśli masz pytanie, opublikuj je na powiązanej stronie dyskusji
ekranu pomocy, klikając kartę ***Dyskusja*** u góry strony ekranu
pomocy.

## Układ strony ekranu pomocy

### Opis

Każdy ekran pomocy powinien zawierać sekcję "**Opis**". Sekcja ta
zawiera więcej szczegółów na temat działania ekranu i jest używana w
tabelach ekranów pomocy w całej tej wiki. <a
href="https://docs.joomla.org/Menu_Management#Menu_Management_Help_Screens"
class="mw-redirect" title="Menu Management">Tutaj znajduje się przykład użycia</a>.

Nie ma określonego formatu tej sekcji, ponieważ opis powinien
bezpośrednio odpowiadać przeznaczeniu i funkcjonalności ekranu. Opis
może zawierać podsekcje przedstawiające bardziej szczegółowe
informacje. Staraj się, aby opis był krótki i konkretny; jeśli opis
jest długi, rozważ użycie wypunktowania w celu jego podsumowania.

## Jak uzyskać dostęp

Każdy ekran pomocy powinien zawierać sekcję **Jak uzyskać dostęp**,
która przedstawia kroki wymagane do przejścia do opisywanego ekranu.
Może to być zbędne, ponieważ użytkownik musi znajdować się na ekranie
administratora, aby pobrać ekran pomocy. Pamiętaj, że ekrany pomocy
można pobierać na wiele różnych sposobów. Na przykład osoba korzystająca
z wyszukiwarki w celu sprawdzenia, jak coś zrobić, może trafić na ekran
pomocy w wiki, nie korzystając wcześniej z systemu pomocy.

#### Uwagi:

- Jeśli do ekranu można przejść z innego ekranu, nazwa tego ekranu
  powinna być odnośnikiem do jego ekranu pomocy.
- W przypadku przycisków, w tym przycisków paska narzędzi, „klikasz” je,
  ale elementy menu „wybierasz”. Konsekwentne stosowanie tej terminologii
  powinno pomóc użytkownikom.
- Aby ułatwić renderowanie prawej strzałki ( → ), **Ten
  wskazuje → na tamten**.

### Zrzut ekranu

Zrzut ekranu przedstawiający ogólny wygląd ekranu.

#### Uwagi:

- Obrazy zrzutów ekranu mogą mieć dowolną szerokość, ale do większych
  obrazów należy dodać \|800px w kodzie źródłowym.
- Nazwa pliku powinna być zgodna z naszymi
  <a href="https://docs.joomla.org/JDOC:Image_naming_convention"
  class="mw-redirect" title="JDOC:Image naming convention">standardowymi konwencjami nazewnictwa</a> dla ekranów pomocy.
  **Help-3x-***\<menu
  system-path-in-lowercase-separated-by-dashes\>***-screen-en.png**.
  Na przykład zrzut ekranu menedżera artykułów powinien mieć nazwę
  **\[\[File:Help-3x--content-article-manager-screen-en.png\]\]**.
- Nazwa pliku powinna zawsze zawierać na końcu kod języka; w przypadku
  języka angielskiego dodaje się -en.
- Możesz używać plików .png lub .jpg.

## Pola formularza (według karty)

### Karta Szczegóły

Ta sekcja powinna być uwzględniana tylko na ekranach pomocy opisujących
ekrany zawierające formularz. Dotyczy to wszystkich ekranów dodawania i
edycji, ale także ekranów takich jak Globalna konfiguracja witryny
oraz wyskakujących okien modalnych, takich jak <a
href="https://docs.joomla.org/Help4.x:Components_Article_Manager_Options"
title="Help4.x:Components Article Manager Options">Help4.x:Opcje menedżera artykułów komponentu</a>.

### Inne typy kart

Jeśli pola są pogrupowane w zestawy pól lub karty, pogrupuj pola pod
śródtytułami.

### Nagłówki kolumn

Ta sekcja powinna być uwzględniana tylko na ekranach pomocy opisujących
ekrany menedżera zaplecza, czyli takie, na których wyświetlana jest
lista elementów. Ta sekcja powinna opisywać każdą kolumnę listy.

### Filtry listy

Ta sekcja powinna być uwzględniana tylko na ekranach pomocy opisujących
ekrany menedżera zaplecza, czyli takie, na których wyświetlana jest
lista elementów. Ta sekcja powinna opisywać sposób korzystania z
filtrów listy w celu filtrowania zawartości ekranu. Zobacz
<a href="https://docs.joomla.org/Screen.content.15#List_Filters"
title="Screen.content.15">Screen.content.15#List_Filters</a> jako przykład
z wersji 1.5.

### Opcje

Ta sekcja powinna być uwzględniana tylko na ekranach pomocy, na których
znajduje się przycisk paska narzędzi Opcje, otwierający modalny pod ekran
opcji. Jeśli opcji jest wiele i ekran pomocy stałby się nadmiernie długi,
gdyby opisano je tutaj, należy zamieścić odsyłacz do oddzielnego ekranu
pomocy z sufiksem „\_Options”. Przykład można znaleźć na stronie <a
href="https://docs.joomla.org/Help4.x:Components_Article_Manager_Options"
title="Help4.x:Components Article Manager Options">Opcje menedżera
artykułów</a>.

Ponieważ modalny ekran Opcje jest zwykle podzielony na karty, należy dodać
podsekcję w tej sekcji dla każdej karty. Jeśli na przykład istnieje karta
oznaczona etykietą „Układ edycji”, należy dodać nagłówek trzeciego poziomu
o tej nazwie, a następnie w tej podsekcji opisać każde z dostępnych pól.
Każdą podsekcję należy rozpocząć od zrzutu ekranu odpowiedniego panelu
Opcje.

### Pasek narzędzi

Oczywiście ta sekcja powinna być uwzględniana tylko na ekranach pomocy, na
których znajduje się pasek narzędzi.

Opisuje dostępne przyciski i powiązane z nimi funkcje. Należy tutaj używać
**fragmentów**, ponieważ wiele z nich będzie takich samych dla różnych
ekranów. Najlepiej zamieścić ilustrację paska narzędzi.

Pierwsze słowo powinno zawsze być czasownikiem i, jeśli nie jest to
czasownik nieregularny, powinno również kończyć się literą „s”. Oznacza to,
że opis należy sformułować tak, jakby podmiotem było słowo „to”, ale pominąć
podmiot w zdaniu. Dzięki temu zdanie będzie w rzeczywistości fragmentem
zdania. Na przykład:

- Zamiast „Aby znaleźć zakopane skarby, kliknij ten przycisk”
  - napisz „Znajduje zakopane skarby”.
- Zamiast „Możesz kliknąć ten przycisk, aby wstawić zdjęcie Johna
  Stamosa do bieżącego dokumentu”
  - napisz „Wstawia zdjęcie Johna Stamosa”.
- Zamiast „Poinformuj siebie, że zdjęcie Johna Stamosa jest tym samym co
  zakopany skarb”
  - napisz „Informuje, że zdjęcie Johna Stamosa jest tym samym co
    zakopany skarb”.

Ponieważ wiele pasków narzędzi jest takich samych na wielu ekranach,
konwencja nazewnictwa plików obrazów pasków narzędzi ma ułatwiać ponowne
wykorzystywanie obrazów pasków narzędzi wszędzie tam, gdzie to możliwe.
Obrazy pasków narzędzi powinny stosować następującą konwencję nazewnictwa:
Help\<version\>-Toolbar-\<iconslist\>.png, gdzie \<iconslist\> to lista
legend paska narzędzi rozdzielonych znakiem „-”. Każde słowo powinno
zaczynać się wielką literą, a spacje i znak „&” należy usunąć. Na przykład:
Help30-Toolbar-New-Edit-Delete-Options-Help.png

### Przetwarzanie wsadowe

Ta sekcja powinna być uwzględniana tylko na ekranach pomocy, na których
dostępna jest funkcja przetwarzania wsadowego. Przykład można znaleźć na
stronie
<a href="https://docs.joomla.org/Help4.x:Components_Banners_Categories"
title="Help4.x:Components Banners Categories">Kategorie banerów</a>.

### Wskazówki

Jak sugeruje nazwa, ta sekcja powinna zawierać wskazówki, podpowiedzi
i sugestie, które mogą pomóc użytkownikowi w wykonywaniu zadań związanych
z ekranem.

*Tłumaczenie: openai.com*