<!--
{
    "source": "https://docs.joomla.org/Chunk4x:Extensions_Plugin_Manager_Edit_Editor_Group",
    "title": "Grupa edytor\u00f3w",
    "description": " ",
    "author": ""
}
-->

## Opis grupy

Wtyczki edytorów pomagają użytkownikom wprowadzanie tekstu ze znacznikami lub układami do specjalnych zastosowań, takich jak fragmenty kodu HTML lub kod. Aby użyć edytora, programista oznacza pole wprowadzania danych jako typ `Editor`. Jeśli nie są włączone żadne wtyczki edytorów, jest ono wyświetlane jako zwykłe pole tekstowe. Jeśli włączona jest co najmniej jedna wtyczka edytora, używana jest domyślna wtyczka witryny ustawiona w konfiguracji globalnej, chyba że zostanie zastąpiona przez wtyczkę preferowaną przez użytkownika, ustawioną w profilu użytkownika. Joomla ma trzy podstawowe wtyczki edytorów wymienione poniżej. Mogą być dostępne dodatkowe wtyczki edytorów innych firm. Niektóre edytory mają bardzo duży wybór opcji.

### Edytor — CodeMirror

Edytor CodeMirror to edytor kodu zapewniający funkcje lepiej dostosowane do kodu źródłowego. Oferuje podświetlanie składni kodu dla wielu języków programowania. Może wskazywać niepasujące znaczniki, a także pomaga zachować spójne wcięcia kodu.

![Formularz opcji edytora CodeMirror](../../../pl/images/plugins/plugin-group-editors/01-codemirror.png)

- **Numery wierszy** Wyświetla numery wierszy w edytorze.
- **Zwijanie kodu** Umożliwia zwijanie bloków kodu.
- **Obszary pomocnicze** Znacznik kodu i zwijanie kodu.
- **Podświetlanie aktywnego wiersza** Podświetla wiersz, w którym znajduje się kursor.
- **Podświetlanie zgodnych zaznaczeń** Podświetla wystąpienia zaznaczonego słowa w całym dokumencie.
- **Dopasowywanie znaczników** Podświetla pasujące znaczniki.
- **Dopasowywanie nawiasów** Podświetla pasujące nawiasy.
- **Uzupełnianie znaczników** Automatyczne uzupełnianie znaczników.
- **Uzupełnianie nawiasów** Automatyczne uzupełnianie nawiasów.
- **Mapa klawiszy** Sprawia, że CodeMirror działa jak inne popularne edytory.
- **Przełączanie trybu pełnoekranowego** Wybierz klawisz funkcyjny używany do przełączania trybu pełnoekranowego.
- **Używanie klawiszy modyfikujących** Wybierz dowolne klawisze modyfikujące, które mają być używane z klawiszem przełączania trybu pełnoekranowego.

### Edytor — brak

Ta wtyczka ładuje podstawowy edytor tekstu. Tej opcji można użyć podczas wklejania kodu HTML z innego źródła, gdy nie chcesz, aby kod HTML został zmieniony przez edytor WYSIWYG. Ta wtyczka nie ma żadnych opcji.

![Wtyczka edytora Brak nie ma żadnych opcji](../../../pl/images/plugins/plugin-group-editors/02-none.png)

### Edytor — TinyMCE

Edytor TinyMCE jest edytorem WYSIWYG i domyślnym edytorem do wprowadzania kodu HTML w Joomla!.

![Formularz opcji dodatku TinyMCE](../../../pl/images/plugins/plugin-group-editors/03-tinymce.png)

- **Karta wyboru zestawu** Wybierz funkcjonalność *Zestaw 2*, *Zestaw 1* lub *Zestaw 0*. Po wybraniu *Zestawu 2* widoczny jest edytor do użytku *publicznego*. Wybrany *Zestaw 1* jest domyślny dla menedżerów i użytkowników zarejestrowanych, a wybrany *Zestaw 0* jest domyślny dla administratorów, redaktorów i superużytkowników.

Każda karta zawiera długą listę opcji, których tutaj nie przedstawiono. Poniższa lista zawiera wybrane opcje.

- **Skórka witryny** Wybierz skórkę, która zostanie zastosowana do edytora TinyMCE wyświetlanego w witrynie.
- **Skórka administratora** Wybierz skórkę, która zostanie zastosowana do edytora TinyMCE wyświetlanego na zapleczu administratora.
- **Tryb paska narzędzi** Określa sposób wyświetlania przycisków paska narzędzi, które nie znajdują się w pierwszym wierszu.
- **Przeciąganie i upuszczanie obrazów** Włącz przeciąganie i upuszczanie obrazów w celu ich przesyłania.
- **Katalog obrazów** Katalog zawierający pliki obrazów, które mają być wyświetlane względem domyślnego folderu obrazów (ustawionego w Media > Opcje).
- **Kodowanie encji** Określa sposób kodowania encji HTML. Zalecane ustawienie to `raw`. `named` = używane jest kodowanie za pomocą nazw encji (na przykład `<`). `numeric` = używane jest numeryczne kodowanie HTML (na przykład `%03c`). raw = encje HTML nie są kodowane. Należy pamiętać, że wyszukiwanie treści może nie działać prawidłowo, jeśli ustawienie nie ma wartości `raw`.
- **Automatyczny wybór języka** Jeśli wybrano Tak, język edytora będzie automatycznie zgodny z wybranym językiem interfejsu. Jeśli dany język TinyMCE nie istnieje, językiem edytora będzie domyślnie angielski.
- **Kierunek tekstu** Określa, czy język jest zapisywany od *lewej do prawej*, czy od *prawej do lewej* (na przykład arabski). Domyślnie jest to *od lewej do prawej*.
- **Klasy CSS szablonu** Określa, czy ładować plik *editor.css*. Jeśli taki plik nie zostanie znaleziony dla domyślnego szablonu, używany jest plik *editor.css* z szablonu systemowego. Domyślnie wybrana jest opcja *Tak*.
- **Niestandardowe klasy CSS** Opcjonalna pełna ścieżka URL do niestandardowego pliku CSS. Jeśli zostanie podana, zastępuje ustawienie klas CSS szablonu.
- **Adresy URL** Określa, czy dla odnośników mają być używane względne, czy bezwzględne adresy URL. Domyślnie używane są adresy *względne*.
- **Nowe wiersze** Określa, czy nowe wiersze mają być interpretowane jako *elementy P*, czy *elementy BR*. Domyślnie są to *elementy P*.
- **Używaj filtra tekstu Joomla** Jeśli opcja jest włączona, dla każdej grupy użytkowników stosowany jest filtr tekstu z konfiguracji globalnej Joomla. Jeśli jest wyłączona, dla wszystkich grup użytkowników używane są filtry zdefiniowane tutaj.
- **Zabronione elementy** Elementy, które zostaną usunięte z tekstu. Domyślnie jest to *applet*, co spowoduje usunięcie elementów applet z tekstu.
- **Dozwolone elementy** Określa, które elementy pozostaną w edytowanym tekście po zapisaniu go przez edytor (domyślny zestaw reguł dla tej opcji jest połączeniem pełnych specyfikacji HTML5 i HTML4).
- **Rozszerzone dozwolone elementy** Opcjonalna lista dozwolonych elementów HTML, które mają zostać dodane do istniejącego zestawu reguł.
- **Zmiana rozmiaru** Włącz lub wyłącz zmianę rozmiaru obszaru edytora (w pionie, a także w poziomie, jeśli włączona jest opcja *Zmiana rozmiaru w poziomie*).
- **Zmiana rozmiaru w poziomie** Włącz lub wyłącz zmianę rozmiaru w poziomie.
- **Ścieżka elementu** Jeśli ustawiono WŁĄCZONE, wyświetla klasy ustawione dla zaznaczonego tekstu.
- **Licznik słów** Włącz lub wyłącz licznik słów.
- **Markdown** Umożliwia używanie składni w stylu Markdown do tworzenia odnośników, list i innych stylów. Ta specjalna składnia jest konwertowana i zapisywana jako zwykły kod HTML. Na przykład użytkownik może wpisać # tekst, aby utworzyć nagłówek, lub **tekst**, aby pogrubić tekst.
- **Zaawansowany obraz** Włącz lub wyłącz bardziej zaawansowane okno dialogowe obrazu.
- **Zaawansowana lista** Włącz lub wyłącz możliwość ustawiania formatów numeracji i typów punktorów na listach uporządkowanych i nieuporządkowanych.
- **Menu kontekstowe** Włącz lub wyłącz menu kontekstowe.
- **Niestandardowy dodatek** Dodaj niestandardowe dodatki TinyMCE do edytora, określając je tutaj.
- **Niestandardowy przycisk** Dodaj niestandardowe przyciski TinyMCE do edytora, określając je tutaj.

*Przetłumaczone przez openai.com*