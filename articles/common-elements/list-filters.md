<!--
{
    "source": "https://docs.joomla.org/Help6.x:List_Filters",
    "title": "Filtry list",
    "description": " ",
    "author": ""
}
-->

## Cel¶

Większość komponentów ma widoki list wyświetlające elementy z bazy danych. Może
ich być setki, być może tysiące, a nawet miliony. Dlatego filtry list służą
do ograniczenia wyświetlanej listy do tych elementów, które najprawdopodobniej
zawierają ten, nad którym chcesz pracować.

Na przykład elementy przeniesione do kosza zwykle nie są domyślnie wyświetlane.
Jeśli chcesz zobaczyć elementy przeniesione do kosza, musisz ustawić filtr
**- Wybierz status -** na **W koszu**. Poniższy zrzut ekranu pokazuje filtry
dla strony artykułów.

## Opcje filtrowania listy artykułów¶

![Lista artykułów](../../../pl/images/common-elements/list-filters/01-articles-list-filter-options.png)

Aby **wyświetlić** lub **ukryć** opcje, wybierz przycisk **Opcje filtrowania**.
Pamiętaj, że opcje są zawsze wyświetlane po powrocie do dowolnej strony, na
której wybrano opcję.

Liczba wyświetlanych opcji różni się w zależności od komponentu. Nawet komponent
Treść, który wyświetla listę artykułów, może mieć dodatkowe filtry. Na przykład
filtr **- Wybierz etap -** jest wyświetlany, jeśli komponent Treść ma włączone
**przepływy pracy**.

## Pasek wyszukiwania

### Wyszukiwanie według tekstu

*Najedź kursorem* na pole *Wyszukiwanie* lub je *wybierz*, aby zobaczyć
*podpowiedź* lub usłyszeć jej odpowiednik w formie *dźwiękowej*, wskazujący,
które pola będą przeszukiwane. Domyślnie wyszukiwany jest wprowadzony tekst
w treści tytułu.

Komponent treści umożliwia wyszukiwanie w identyfikatorze, autorze lub treści
za pomocą prefiksu. Każdy z tych terminów wymaga dwukropka, ale może być
zapisany dowolną *wielkością liter*. Na przykład *ID:19*, *Author:John* lub
*content:lorem ipsum*.

Aby wykonać wyszukiwanie, wprowadź część wyszukiwanej frazy i wybierz ikonę
**Wyszukaj** (<span class="filter-search-bar__button-icon icon-search" aria-hidden="true"></span>).

### Opcje filtrowania i czyszczenie

Przycisk **Opcje filtrowania** służy do przełączania widoku poszczególnych
filtrów. Jeśli komponent nie ma żadnych filtrów, ten przycisk nie będzie
dostępny.

Przycisk **Wyczyść** służy do usuwania wszystkich filtrów i przywracania listy
do stanu bez filtrowania. Jeśli komponent nie ma żadnych filtrów, ten przycisk
nie będzie dostępny.

### Kolejność wyników

Kolejność prezentowania wyników może wybrać użytkownik. W przypadku artykułów
domyślną kolejnością jest *Malejąco według identyfikatora*, co umieszcza
najnowsze artykuły na górze listy. Możesz jednak chcieć wyszukiwać artykuły
według największej liczby wyświetleń — *Malejąco według wyświetleń* — lub
artykuły, które wkrótce znikną — *Rosnąco według zakończenia publikacji*.

Kolejność wyników można zmienić, wybierając ikonę kolejności w nagłówkach kolumn
listy. Domyślna ikona *Malejąco według identyfikatora* jest przedstawiona jako
strzałka skierowana w dół
(<span class="ms-1 icon-caret-down" aria-hidden="true"></span>).
Po odwróceniu kolejności sortowania zmienia się w strzałkę skierowaną w górę —
*Rosnąco według identyfikatora*.

### Liczba wyników

Liczba wyników na liście jest ustawiana na stronie Konfiguracja globalna,
na karcie Witryna, w polu Domyślny limit listy. Domyślna wartość dla nowej
instalacji wynosi 20.

Czasami nie jest to wygodne. Możesz chcieć zobaczyć *50* lub *100* wyników.
Zachowaj ostrożność przy wyborze opcji *Wszystkie*. Pobranie wyników
i wyrenderowanie strony może zająć dużo czasu. Serwer może wyczerpać pamięć
lub przekroczyć limit czasu, powodując błąd krytyczny. Przeglądarka również
może potrzebować dużo czasu na wyświetlenie strony.

Domyślna wartość dla tego zestawu dokumentacji została ustawiona na 5, ponieważ
jest to wystarczająca liczba do celów ilustracyjnych na zrzutach ekranu.

## Jak używać filtrów

Przeznaczenie każdego filtra powinno być oczywiste na podstawie jego etykiety
selektora bez filtrowania. Na przykład filtr artykułów **- Wybierz status -**
oferuje pięć możliwości: *W koszu*, *Nieopublikowane*, *Opublikowane*,
*Zarchiwizowane* i *Wszystkie*. Ostatnia opcja jest funkcjonalnie równoważna
brakowi filtrowania (*- Wybierz status -*).

Po zmianie opcji filtra strona automatycznie ładuje się ponownie, a nowe wyniki
są filtrowane według nowo wybranej opcji.

## Ukrywanie kolumn

Niektóre listy komponentów mają wiele kolumn i mogą być zbyt szerokie dla
ekranu. Dotyczy to szczególnie niektórych tłumaczeń tekstu nagłówków kolumn.
Najbardziej uciążliwym skutkiem jest zawijanie tytułów, przez co trudno je
odczytać.

Aby zrobić więcej miejsca na tytuł, możesz otworzyć rozwijaną listę Kolumny
i wybrać mniej ważne kolumny do ukrycia. Następnie ponownie zamknij listę
Kolumny. Efekt jest natychmiastowy, ponieważ JavaScript ukrywa wybrane kolumny
w układzie. Nadal są one obecne na stronie.

Ustawienia są zapisywane przez przeglądarkę, dlatego będą używane do momentu
ich ponownej zmiany, nawet po wylogowaniu i ponownym zalogowaniu.

*Przetłumaczone przez openai.com*