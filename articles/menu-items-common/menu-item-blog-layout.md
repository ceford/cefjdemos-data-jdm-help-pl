<!--
{
    "source": "https://docs.joomla.org/Help6.x:Menu_Item_Blog_Layout",
    "title": "Uk\u0142ad bloga elementu menu",
    "description": " ",
    "author": ""
}
-->

## Opis

Wszystkie elementy menu mają podobny układ, ale niektóre pola formularza
i niektóre karty różnią się w zależności od typu. Ta strona opisuje kartę
**Układ bloga** używaną w układach artykułów.

## Jak uzyskać dostęp

* Wybierz dowolne **Menu witryny** z menu administratora.
* Wybierz przycisk **Nowy** na pasku narzędzi.
* Wybierz dowolny typ elementu menu komponentu, który ma kartę *Układ bloga*.
* Wybierz kartę **Układ bloga**.

## Zrzut ekranu

![Karta układu bloga elementu menu](../../../pl/images/menu-items-common/menu-item-blog-layout/01-blog-layout-tab.png)

## Pola formularza

### Karta Układ bloga

- **\# Główne artykuły** Liczba artykułów wyświetlanych na całej
  szerokości głównego obszaru wyświetlania. `0` oznacza, że przy użyciu
  pełnej szerokości nie zostaną wyświetlone żadne artykuły. Jeśli artykuł
  zawiera podział *Czytaj więcej...*, zostanie wyświetlona tylko część
  tekstu znajdująca się przed podziałem (tekst wprowadzający).
- **Klasa głównego artykułu** Możesz dodać dowolną klasę CSS na potrzeby
  własnych pomysłów dotyczących stylizacji. Dodaj obramowanie u góry za
  pomocą klasy boxed. Aby ustawić pozycję obrazu, użyj na przykład image-start
  lub image-end. Dodaj image-alternate, aby naprzemiennie uporządkować obrazy
  wprowadzające.
- **\# Artykuły wprowadzające** Określa liczbę artykułów wyświetlanych
  po głównym artykule. Artykuły te będą wyświetlane w liczbie kolumn
  ustawionej w parametrze Kolumny poniżej. Jeśli artykuł zawiera podział
  *Czytaj więcej...*, zostanie wyświetlony tylko tekst znajdujący się przed
  podziałem (tekst wprowadzający), a następnie odnośnik *Czytaj więcej...*.
  Kolejność wyświetlania artykułów określają poniższe parametry Kolejność
  kategorii i Kolejność artykułów.
- **Klasa artykułu** Możesz dodać dowolną klasę CSS na potrzeby własnych
  pomysłów dotyczących stylizacji. Dodaj obramowanie u góry za pomocą klasy
  boxed. Aby ustawić pozycję obrazu, użyj na przykład image-start lub
  image-end. Dodaj image-alternate, aby naprzemiennie uporządkować obrazy
  wprowadzające.
- **\# Kolumny** Liczba kolumn używanych w obszarze Artykułów
  wprowadzających. Zwykle jest to od 1 do 3 (w zależności od używanego
  szablonu). Jeśli użyta zostanie wartość 1, Artykuły wprowadzające będą
  wyświetlane na całej szerokości obszaru wyświetlania, tak jak Główne
  artykuły.
- **Kierunek wielu kolumn** W układach bloga z wieloma kolumnami określa,
  czy artykuły mają być uporządkowane w dół kolumn, czy w poprzek kolumn.
  - *W dół* Umieszczaj artykuły, idąc w dół pierwszej kolumny, a następnie
    przechodząc do kolejnej kolumny.
  - *W poprzek* Umieszczaj artykuły, przechodząc w poprzek kolumn, a następnie
    wracając do pierwszej kolumny.
- **\# Odnośniki** Liczba odnośników wyświetlanych w obszarze Odnośników
  na stronie. Odnośniki te umożliwiają użytkownikowi przejście do
  dodatkowych artykułów, jeśli artykułów jest więcej, niż można zmieścić na
  pierwszej stronie układu bloga.
- **Wyróżnione artykuły**
  - *Pokaż* Wyświetlaj wyróżnione i niewyróżnione artykuły.
  - *Ukryj* Wyświetlaj tylko niewyróżnione artykuły.
  - *Tylko* Wyświetlaj tylko wyróżnione artykuły.
- **Połączony obraz wprowadzający** Jeśli wybrano Tak, kliknięcie obrazu
  wprowadzającego wyświetla artykuł.
- **Uwzględnij podkategorie**
  - *Brak* Zostaną wyświetlone tylko artykuły z bieżącej kategorii.
  - *Wszystkie* Zostaną wyświetlone wszystkie artykuły z bieżącej kategorii
    i wszystkich podkategorii.
  - *1–5* Zostaną wyświetlone wszystkie artykuły z bieżącej kategorii
    i podkategorii do określonego poziomu włącznie.
- **Kolejność kategorii**
  - *Brak kolejności* Artykuły są uporządkowane wyłącznie według Kolejności
    artykułów, bez uwzględniania kategorii.
  - *Tytuł alfabetycznie* Kategorie są wyświetlane w kolejności alfabetycznej
    (od A do Z).
  - *Tytuł odwrotnie alfabetycznie* Kategorie są wyświetlane w odwrotnej
    kolejności alfabetycznej (od Z do A).
  - *Kolejność kategorii* Kategorie są uporządkowane zgodnie z wartością
    w kolumnie Kolejność wprowadzonej w *Artykuły: Kategorie*.
- **Kolejność artykułów**
  - *Kolejność wyróżnionych artykułów* Artykuły są uporządkowane zgodnie
    z wartością w kolumnie Kolejność wprowadzonej w *Artykuły: Wyróżnione*.
  - *Od najnowszych* Artykuły są wyświetlane od najnowszego do najstarszego.
  - *Od najstarszych* Artykuły są wyświetlane od najstarszego do najnowszego.
  - *Tytuł alfabetycznie* Artykuły są wyświetlane według tytułu w kolejności
    alfabetycznej (od A do Z).
  - *Tytuł odwrotnie alfabetycznie* Artykuły są wyświetlane według tytułu
    w odwrotnej kolejności alfabetycznej (od Z do A).
  - *Autor alfabetycznie* Artykuły są wyświetlane według autora w kolejności
    alfabetycznej (od A do Z).
  - *Autor odwrotnie alfabetycznie* Artykuły są wyświetlane według autora
    w odwrotnej kolejności alfabetycznej (od Z do A).
  - *Najwięcej wyświetleń* Artykuły są wyświetlane według liczby wyświetleń,
    zaczynając od artykułu z największą liczbą wyświetleń i kończąc na tym
    z najmniejszą liczbą wyświetleń.
  - *Najmniej wyświetleń* Artykuły są wyświetlane według liczby wyświetleń,
    zaczynając od artykułu z najmniejszą liczbą wyświetleń i kończąc na tym
    z największą liczbą wyświetleń.
  - *Losowa kolejność* Artykuły są wyświetlane w losowej kolejności.
  - *Kolejność artykułów* Artykuły są uporządkowane zgodnie z wartością
    w kolumnie Kolejność wprowadzonej w sekcji Artykuły.
  - *Odwrotna kolejność artykułów* Artykuły są uporządkowane odwrotnie
    do wartości w kolumnie Kolejność wprowadzonej w sekcji Artykuły.
- **Data sortowania** Data używana podczas sortowania artykułów według daty.
  - *Utworzenia* Użyj daty utworzenia artykułu.
  - *Modyfikacji* Użyj daty modyfikacji artykułu.
  - *Publikacji* Użyj daty rozpoczęcia publikowania artykułu.
  - *Wycofania publikacji* Użyj daty wycofania publikacji artykułu.
- **Paginacja** Paginacja udostępnia u dołu strony odnośniki do stron,
  które umożliwiają użytkownikowi przechodzenie do dodatkowych stron. Są
  one potrzebne, jeśli artykuły nie mieszczą się na jednej stronie.
  - *Ukryj* Odnośniki paginacji nie są wyświetlane. *Uwaga* Użytkownicy
    nie będą mogli przechodzić do dodatkowych stron.
  - *Pokaż* Odnośniki paginacji są wyświetlane w razie potrzeby.
  - *Automatyczne* Wyświetlanie linków do stronicowania w razie potrzeby.
- **Podsumowanie stronicowania** Wyświetlanie numeru bieżącej strony i łącznej liczby stron
  (na przykład *Strona 1 z 2*) na dole każdej strony.

*Przetłumaczone przez openai.com*