<!--
{
    "source": "https://docs.joomla.org/Help4.x:Components_Version_History",
    "title": "Edytowanie historii wersji",
    "description": " ",
    "author": ""
}
-->

## Opis

Wyskakujące okno Historia wersji wyświetla poprzednie wersje edytowanego elementu. Jest
dostępne dla artykułów, banerów i klientów, kontaktów, kanałów informacyjnych,
notatek użytkownika oraz wszystkich kategorii.

Za każdym razem, gdy element zostanie zapisany, automatycznie tworzona jest nowa wersja. Liczba
wersji przechowywanych dla każdego elementu jest ustawiana w opcjach komponentu. Jedną
lub więcej wersji można oznaczyć jako przechowywane na zawsze. Takie wersje nie zostaną
automatycznie usunięte, nawet jeśli zostanie przekroczona maksymalna liczba wersji określona
w opcjach.

**Uwaga:** Jeśli używane jest wersjonowanie, pola niestandardowe nie są przechowywane w różnych wersjach.

## Jak uzyskać dostęp

Wybierz przycisk **Wersje** na pasku narzędzi strony edycji elementu.

## Zrzut ekranu

![Wyskakujące okno historii wersji](../../../pl/images/common-elements/edit-version-history/01-versions-dialog.png)

## Nagłówki kolumn

- **Pole wyboru** Zaznacz to pole, aby wybrać jeden lub więcej elementów. Aby wybrać wszystkie
elementy, zaznacz pole w nagłówku kolumny. Po zaznaczeniu pól
wybierz przycisk na pasku narzędzi, aby wykonać działanie na wybranych elementach.
- **Data** Godzina i data zapisania wersji. Wybranie tego
łącza otwiera podgląd tej wersji w wyskakującym oknie. Należy pamiętać, że po jednej
z dat będzie wyświetlany symbol gwiazdki. Oznacza to, że jest to
wersja aktualnie zapisana i edytowana.
- **Informacja o wersji** Informacja o wersji może służyć do identyfikowania charakteru
zmian między kolejnymi wersjami. Informacja o wersji wprowadzona przed zapisaniem
elementu będzie wyświetlana w tej kolumnie.
- **Przechowuj na zawsze** Ta kolumna pokazuje, czy wersja została oznaczona jako
przechowywana na zawsze. Zwykle każda wersja jest przechowywana zgodnie z
ustawieniami na stronie opcji komponentu. Domyślne ustawienia określają
maksymalną liczbę 10 poprzednich wersji elementu. Gdy element zostanie zapisany, a
ma już 10 zapisanych wersji, najstarsza wersja zostanie usunięta. Jeśli wersja zostanie
oznaczona jako przechowywana na zawsze, nie będzie liczona jako jedna z zapisanych
wersji i nie zostanie usunięta po osiągnięciu maksymalnej liczby.
  - Aby włączyć lub wyłączyć stan „Przechowuj na zawsze”, wybierz przycisk *Nie* lub *Tak* albo zaznacz
  pole wyboru wersji, a następnie wybierz przycisk „Włącz/wyłącz przechowywanie” na pasku narzędzi.
- **Autor** Użytkownik, który zapisał tę wersję.
- **Liczba znaków** Łączna liczba znaków zapisanych w tej wersji. Należy
pamiętać, że obejmuje ona nazwy kolumn bazy danych, a także rzeczywiste
wpisane znaki.

## Pasek narzędzi

- **Przywróć** Bieżąca wersja elementu jest oznaczona gwiazdką
po prawej stronie daty. Aby przywrócić jedną z pozostałych zapisanych
wersji, zaznacz pole wyboru żądanej wersji i wybierz przycisk
„Przywróć”. Bieżąca wersja elementu zostanie zastąpiona
wybraną wersją, a ekran edycji zostanie ponownie załadowany z przywróconą
wersją w edytorze.
- **Podgląd** Aby wyświetlić podgląd wersji, wybierz kolumnę Data dla żądanej
wersji albo zaznacz pole wyboru, a następnie wybierz przycisk Podgląd. W osobnym wyskakującym
oknie zostanie wyświetlona wybrana wersja elementu.
- **Porównaj** Aby porównać dwie wersje i sprawdzić, co zostało zmienione, zaznacz
pola wyboru obu wersji, a następnie wybierz przycisk Porównaj. Zostanie otwarte
nowe okno przeglądarki z listą zmienionych pól i zmian
wprowadzonych w tych polach.
  - Pierwsza kolumna zawiera nazwę pola, druga starszą wersję, a
trzecia nowszą wersję; ostatnia kolumna wyróżnia
różnice między obiema wersjami.
- **Włącz/wyłącz przechowywanie** Ten przycisk włącza lub wyłącza funkcję „Przechowuj na zawsze” dla
wersji. Zwykle najstarsza wersja elementu zostanie automatycznie usunięta,
gdy maksymalna liczba wersji (ustawiona w opcjach komponentu) zostanie
przekroczona. Jeśli ustawisz dla wersji właściwość „Przechowuj na zawsze”, nigdy nie zostanie ona automatycznie usunięta.
- **Usuń** Ten przycisk umożliwia ręczne usunięcie jednej lub większej liczby wersji. Zaznacz
pole wyboru wersji, które mają zostać usunięte, a następnie wybierz przycisk Usuń. Pamiętaj, że
nie powoduje to usunięcia edytowanego elementu. Usuwa tylko historię wersji
elementu.

*Przetłumaczone przez openai.com*