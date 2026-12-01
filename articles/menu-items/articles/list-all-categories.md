<!--
{
    "source": "https://docs.joomla.org/Help4.x:Menu_Item:_List_All_Categories",
    "title": "Wy\u015bwietl wszystkie kategorie",
    "description": " ",
    "author": ""
}
-->

## Opis

Typ pozycji menu *Wyświetl wszystkie kategorie w drzewie kategorii artykułów* służy
do wyświetlania kategorii w postaci hierarchicznej listy. W zależności od wybranych
opcji tego układu można kliknąć tytuł kategorii, aby wyświetlić artykuły w
tej kategorii.

### Elementy wspólne

Niektóre aspekty tej strony zostały opisane w osobnych artykułach pomocy:

* [Paski narzędzi](jdocmanual?article=help/common-elements/toolbars).
* [Karta Szczegóły](jdocmanual?article=help/menu-items-common/menu-item-details).
* [Karta Kategoria](jdocmanual?article=help/menu-items-common/menu-item-category).
* [Karta Układ bloga](jdocmanual?article=help/menu-items-common/menu-item-blog-layout).
* [Karta Układy list](jdocmanual?article=help/menu-items-common/menu-item-list-layouts).
* [Karta Opcje](jdocmanual?article=help/menu-items-common/menu-item-article-options).
* [Karta Integracja](jdocmanual?article=help/menu-items-common/menu-item-integration).
* [Karta Typ łącza](jdocmanual?article=help/menu-items-common/menu-item-link-type).
* [Karta Wyświetlanie strony](jdocmanual?article=help/menu-items-common/menu-item-page-display).
* [Karta Metadane](jdocmanual?article=help/menu-items-common/menu-item-metadata).
* [Karta Powiązania](jdocmanual?article=help/common-elements/edit-associations).
* [Karta Przypisywanie modułów](jdocmanual?article=help/menu-items-common/menu-item-module-assignment).

## Jak uzyskać dostęp

W menu administratora wybierz **Menu → \[nazwa menu\]**.

Aby dodać pozycję menu:

1.  Wybierz przycisk **Utwórz** na pasku narzędzi.
2.  Wybierz przycisk **Wybierz** typu pozycji menu.
3.  Wybierz pozycję **Artykuły**.
4.  Wybierz pozycję **Wyświetl wszystkie kategorie w drzewie kategorii artykułów**.

Aby edytować pozycję menu:

- wybierz **Tytuł** z listy

## Zrzut ekranu

![Pozycja menu Artykuły Wyświetl wszystkie kategorie — karta szczegółów](../../../../pl/images/menu-items/articles/list-all-categories/01-details-tab.png)

## Pola formularza

- **Tytuł** Tytuł, który będzie wyświetlany dla tej pozycji menu.
- **Alias** Wewnętrzna nazwa pozycji menu. Zwykle można pozostawić
  to pole puste, a Joomla wstawi domyślną wartość na podstawie tytułu, małymi literami
  i z myślnikami zamiast spacji.

### Karta Szczegóły

#### Lewy panel

- **Typ pozycji menu** Typ pozycji menu wybrany podczas tworzenia tej pozycji menu. Może to być jeden z podstawowych typów pozycji menu lub typ pozycji menu udostępniany przez zainstalowane rozszerzenie.
- **Wybierz kategorię najwyższego poziomu**
  - *Główna* Uwzględnij wszystkie kategorie artykułów.
  - W przeciwnym razie wybierz żądaną kategorię najwyższego poziomu. Wszystkie podkategorie wybranej kategorii zostaną wyświetlone w pozycji menu.
- **Łącze** Wygenerowane przez system łącze dla tej pozycji menu. Tego pola
  nie można zmienić i służy ono wyłącznie do celów informacyjnych.
- **Okno docelowe** Wybierz z listy rozwijanej.
- **Styl szablonu** Wybierz z listy rozwijanej.

#### Prawy panel

- **Menu** Pokazuje, w którym menu pojawi się łącze.

### Karta Kategorie

![Pozycja menu Artykuły Wyświetl wszystkie kategorie — karta kategorii](../../../../pl/images/menu-items/articles/list-all-categories/02-categories-tab.png)

- **Opis kategorii najwyższego poziomu** Wyświetl opis kategorii najwyższego poziomu.
- **Alternatywny opis** Wprowadź opis zastępujący opis kategorii dla pozycji menu.
- **Poziomy podkategorii** Określ, ile poziomów podkategorii ma być wyświetlanych.
- **Puste kategorie** Wyświetlaj kategorie, które nie zawierają żadnych artykułów
  ani podkategorii.
- **Opisy podkategorii** Wyświetlaj opis podkategorii.
- **Liczba artykułów w kategorii** Wyświetlaj łączną liczbę artykułów w każdej kategorii.

### Karta Układ bloga

Opcje układu bloga kontrolują wygląd zagłębiania się w kategorię, jeśli
skutkuje ono układem bloga.

Formularz układu bloga ma inny układ niż ten opisany w sekcji Elementy wspólne
powyżej, ale pola są podobne.

### Karta Współdzielone

Współdzielone opcje mają zastosowanie do opcji współdzielonych dla układów listy, bloga i wyróżnionych, chyba że zostaną zmienione w ustawieniach menu.

![Pozycja menu Artykuły Wyświetl wszystkie kategorie — karta kategorii](../../../../pl/images/menu-items/articles/list-all-categories/03-shared-tab.png)

- **Paginacja** Paginacja udostępnia u dołu strony łącza do stron, które umożliwiają użytkownikowi przechodzenie do kolejnych stron. Są one potrzebne, jeśli artykuły nie zmieszczą się na jednej stronie.
  - *Ukryj* Łącza paginacji nie są wyświetlane. *Uwaga* Użytkownicy nie będą mogli przechodzić do kolejnych stron.
  - *Pokaż* Łącza paginacji są wyświetlane w razie potrzeby.
  - *Automatycznie* Łącza paginacji są wyświetlane w razie potrzeby.
- **Podsumowanie paginacji** Wyświetlaj numer bieżącej strony i liczbę wszystkich stron
  (na przykład *Strona 1 z 2*) u dołu każdej strony.

## Wskazówki

- Kategorie można *zagnieżdżać* na poziomach, podobnie jak foldery na dysku.
  Teoretycznie nie ma bezwzględnego limitu liczby poziomów, które można
  utworzyć. Jednak w praktyce zaleca się ograniczenie liczby poziomów do
  minimum. Układ Pokaż wszystkie kategorie może nie działać poprawnie, jeśli
  liczba wyświetlanych poziomów jest większa niż 5.
- Jeśli ustawisz tytuły kategorii jako klikalne, użytkownik może przejść do
  szczegółów kategorii. W takim przypadku zwykle zobaczy element menu Lista
  kategorii albo Blog kategorii, w zależności od wybranej opcji. Jeśli dla tej
  kategorii istnieje już element menu (na przykład element menu Blog
  kategorii), ten element menu zostanie wyświetlony podczas przechodzenia do
  szczegółów, a ustawione dla niego opcje będą sterować wyświetlaniem strony.
  W przeciwnym razie wyświetlaniem strony będą sterować opcje ustawione dla
  bieżącego elementu menu Pokaż wszystkie kategorie.
- Opcję przechodzenia do listy lub bloga można ustawić w 2 miejscach.
  - W sekcji *Artykuły: Opcje* można ustawić wartość domyślną dla wszystkich kategorii.
  - W sekcji *Kategoria: Edytuj* można ustawić wartość dla konkretnej kategorii. Jeśli
    zostanie ona ustawiona, zastąpi wartość domyślną.
- Aby dostosować *Format daty*, można użyć `D M Y` dla dnia, miesiąca i roku albo `d-m-y`
  dla krótkiej wersji, na przykład 17-08-05. Jeśli pole pozostanie puste, zostanie użyte
  tłumaczenie klucza DATE_FORMAT_LC1 z pliku językowego.

*Przetłumaczone przez openai.com*