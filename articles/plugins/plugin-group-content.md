<!--
{
    "source": "https://docs.joomla.org/Chunk4x:Extensions_Plugin_Manager_Edit_Content_Group",
    "title": "Grupa tre\u015bci",
    "description": " ",
    "author": ""
}
-->

## Opis grupy

### Treść — Potwierdzenie zgody

![Wtyczka Treść — potwierdzenie zgody](../../../pl/images/plugins/plugin-group-content/01-confirmconsent.png)

- **Skrócona polityka prywatności** Krótka informacja, która zostanie wyświetlona nad polem wyboru zgody na przetwarzanie danych osobowych.
- **Artykuł dotyczący prywatności** W razie potrzeby wybierz lub utwórz artykuł dotyczący prywatności, do którego będzie prowadzić formularz.

Więcej informacji można znaleźć w sekcji Potwierdzenie zgody na przetwarzanie danych osobowych — konfiguracja wtyczki

### Treść — Kontakt

![Wtyczka Treść — kontakt](../../../pl/images/plugins/plugin-group-content/02-contact.png)

- **Przekierowanie** Nazwę autora można połączyć z:
  - Powiązaną stroną kontaktową.
  - Stroną internetową określoną w powiązanym profilu kontaktu.
  - Adresem e-mail określonym w powiązanym profilu kontaktu.
- **Zastosuj odsyłacz także do aliasu nazwy** Połącz z rzeczywistymi danymi użytkownika, nawet jeśli w opcjach artykułu ustawiono alias autora.

### Treść — Maskowanie adresów e-mail

Ta wtyczka maskuje wszystkie adresy e-mail w treści za pomocą języka JavaScript, aby udaremnić działanie spambotów. Pomaga to zapobiegać dodawaniu adresów e-mail zawartych w artykułach do list spamu. Maskowanie adresów e-mail można wyłączyć w artykule, umieszczając w dowolnym miejscu jego treści ciąg {emailcloak=off}. W takim przypadku żadne adresy e-mail w artykule nie zostaną zamaskowane przez tę wtyczkę.

![Wtyczka Treść — maskowanie adresów e-mail](../../../pl/images/plugins/plugin-group-content/03-emailcloak.png)

- **Tryb** Sposób wyświetlania adresów e-mail. Dostępne opcje to *Jako odsyłacz mailto* lub *Jako tekst bez odsyłacza*.

### Treść — Pola

Ta wtyczka umożliwia wyświetlanie pola niestandardowego wstawionego za pomocą wtyczki *Przycisk — Pola* lub bezpośrednio w obszarze edytora przy użyciu składni: `{field #}`.

![Wtyczka Treść — pola](../../../pl/images/plugins/plugin-group-content/04-fields.png)

Składnia:

- **`{field 1}`** wyświetli pole o identyfikatorze 1.
- **`{field 1,foo}`** wyświetli wybrane pole przy użyciu alternatywnego układu `foo`.
- **`{fieldgroup 2}`** wyświetli wszystkie pola należące do grupy pól o identyfikatorze 2.

### Treść — Inteligentne wyszukiwanie

Zmiany w treści nie zaktualizują indeksu inteligentnego wyszukiwania, jeśli ta wtyczka nie zostanie włączona.

![Wtyczka Treść — inteligentne wyszukiwanie](../../../pl/images/plugins/plugin-group-content/05-finder.png)

### Treść — Joomla

![Wtyczka Treść — Joomla](../../../pl/images/plugins/plugin-group-content/06-joomla.png)

- **Sprawdzanie usuwania kategorii** Sprawdź, czy kategorie są całkowicie puste, zanim zostaną usunięte.
- **E-mail dotyczący nowego artykułu w witrynie** Wyślij wiadomość e-mail do użytkowników, jeśli opcja *Wyślij wiadomość e-mail* jest ustawiona na *Tak*, gdy nowy artykuł zostanie przesłany za pośrednictwem strony frontowej.

### Treść — Wczytywanie modułów

Ta wtyczka umożliwia umieszczenie modułu w artykule za pomocą składni: `{loadposition xx}`, gdzie `xx` jest zdefiniowanym przez użytkownika kodem pozycji. Na przykład jeśli utworzysz moduł z wartością pozycji `myposition1`, wpisanie tekstu `{loadposition myposition1}` w artykule spowoduje wyświetlenie tego modułu w tym miejscu artykułu.

![Wtyczka Treść — wczytywanie modułów](../../../pl/images/plugins/plugin-group-content/07-loadmodule.png)

- **Styl** Styl wczytanego modułu.

### Treść — Podział strony

Ta wtyczka dodaje funkcję spisu treści do artykułu podzielonego na strony. Odbywa się to automatycznie za pomocą przycisku Podział strony dodanego w dolnej części panelu tekstowego w artykule. Kod HTML jest zamieszczony tutaj jako odniesienie do dostępnych opcji. Podział strony będzie wyświetlany w oknie tekstowym jako zwykła linia pozioma.

![Wtyczka Treść — podział strony](../../../pl/images/plugins/plugin-group-content/08-pagebreak.png)

- **Pokaż tytuł witryny** Określa, czy atrybuty tytułu i nagłówka z wtyczki zostaną dodane do znacznika tytułu witryny.
- **Nagłówek indeksu artykułu** Pokaż lub ukryj nagłówek indeksu artykułu. Nagłówek jest wyświetlany nad spisem treści.
- **Niestandardowy nagłówek indeksu artykułu** Wprowadź niestandardowy tekst nagłówka indeksu artykułu. Jeśli pole pozostanie puste, zostanie użyta wartość standardowa.
- **Spis treści** Określa, czy spis treści dla artykułów wielostronicowych ma być ukryty, czy wyświetlany.
- **Pokaż wszystko** Określa, czy użytkownicy mają mieć możliwość wyświetlenia wszystkich stron artykułu.
- **Styl prezentacji** Wyświetlaj artykuł na oddzielnych stronach, kartach lub w suwakach.

### Treść — Nawigacja po stronach

Ten dodatek umożliwia dodanie do artykułów odnośników nawigacyjnych Następny i Poprzedni, na przykład podczas korzystania z układu bloga lub listy. Tę funkcję można kontrolować za pomocą następujących parametrów Joomla!:

- **Pokaż nawigację** na ekranie Konfiguracja globalna — Artykuły
- **Pokaż nawigację** w sekcji Parametry — Komponent na ekranie Pozycja menu — Nowa/Edycja — Parametry — Komponent dla układów artykułów.

Należy pamiętać, że jeśli dodatek Nawigacja po stronach jest wyłączony na tym ekranie, nawigacja po stronach nie będzie wyświetlana, a powyższe ustawienia parametrów nie będą miały żadnego wpływu.

![Dodatek podziału strony treści](../../../pl/images/plugins/plugin-group-content/09-pagenavigation.png)

- **Pozycja** Pozycja odnośnika nawigacyjnego. Dostępne opcje to *Nad artykułem* lub *Pod artykułem*.
- **Względem** Określa położenie względem parametrów pozycji. Opcja Treść umieści go bezpośrednio nad treścią artykułu lub pod nią. Opcja Cały artykuł umieści go nad pełnym widokiem, obejmującym tytuł i odnośnik „Czytaj więcej”, lub pod nim.
- **Tekst odnośnika** Wybierz, co ma być wyświetlane jako tekst odnośnika.

### Treść — Głosowanie

![Dodatek głosowania treści](../../../pl/images/plugins/plugin-group-content/10-vote.png)

- **Pozycja** Pozycja głosowania.

*Przetłumaczone przez openai.com*