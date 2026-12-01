<!--
{
    "source": "https://docs.joomla.org/Help4.x:Menu_Item:_Create_Article",
    "title": "Utw\u00f3rz artyku\u0142",
    "description": " ",
    "author": ""
}
-->

## Opis

Element menu *Utwórz artykuł* umożliwia użytkownikom przesłanie artykułu za pośrednictwem interfejsu witryny. Zwykle jest on dostępny tylko dla użytkowników, którzy zalogowali się do witryny od strony frontowej. Użytkownicy muszą mieć uprawnienia do tworzenia artykułów.

### Elementy wspólne

Niektóre aspekty tej strony zostały omówione w osobnych artykułach pomocy:

* [Paski narzędzi](jdocmanual?article=help/common-elements/toolbars).
* [Karta Szczegóły](jdocmanual?article=help/menu-items-common/menu-item-details).
* [Karta Typ odnośnika](jdocmanual?article=help/menu-items-common/menu-item-link-type).
* [Karta Wyświetlanie strony](jdocmanual?article=help/menu-items-common/menu-item-page-display).
* [Karta Metadane](jdocmanual?article=help/menu-items-common/menu-item-metadata).
* [Karta Powiązania](jdocmanual?article=help/common-elements/edit-associations).
* [Karta Przypisanie modułów](jdocmanual?article=help/menu-items-common/menu-item-module-assignment).

## Jak uzyskać dostęp

Wybierz **Menu → \[nazwa menu\]** z menu administratora.

Aby dodać element menu:

1.  Wybierz przycisk **Utwórz** na pasku narzędzi.
2.  Wybierz przycisk *Wybierz* **Typ elementu menu**.
3.  Wybierz element **Artykuły** w wyskakującym oknie dialogowym.
4.  Wybierz element **Utwórz artykuł**.

Aby edytować element menu:

- Wybierz **Tytuł** z listy

## Zrzut ekranu

![Karta szczegółów elementu menu Artykuły — Utwórz artykuł](../../../../pl/images/menu-items/articles/create-article/01-details-tab.png)

## Pola formularza

- **Tytuł** Tytuł wyświetlany dla tego elementu menu.
- **Alias** Wewnętrzna nazwa elementu menu. Zwykle można pozostawić to pole puste, a Joomla wypełni je domyślną wartością na podstawie tytułu, zapisaną małymi literami i z myślnikami zamiast spacji.

### Szczegóły

#### Lewy panel

- **Typ elementu menu** Typ elementu menu wybrany podczas tworzenia tego elementu menu. Może to być jeden z podstawowych typów elementów menu lub typ elementu menu udostępniony przez zainstalowane rozszerzenie.
- **Odnośnik** Wygenerowany przez system odnośnik do tego elementu menu. Tego pola nie można zmienić; służy ono wyłącznie do celów informacyjnych.
- **Okno docelowe** Wybierz opcję z rozwijanej listy.
- **Styl szablonu** Wybierz opcję z rozwijanej listy.

#### Prawy panel

- **Menu** Pokazuje, w którym menu pojawi się odnośnik.

### Opcje

![Karta szczegółów elementu menu Artykuły — Utwórz artykuł](../../../../pl/images/menu-items/articles/create-article/02-options-tab.png)

- **Określona kategoria**
  - *Tak* Artykuły zostaną przypisane do określonej kategorii. Użytkownik nie będzie mógł wybrać kategorii.
  - *Nie* Użytkownik może wybrać kategorię z pola listy. Wyświetlone zostaną tylko kategorie, dla których użytkownik ma uprawnienie *Tworzenie*.
- **Przekierowanie po przesłaniu/anulowaniu** Wybierz stronę, na którą użytkownik zostanie przekierowany po pomyślnym przesłaniu artykułu.
- **Niestandardowe przekierowanie po anulowaniu**
  - *Tak* Ustaw stronę, na którą użytkownik zostanie przekierowany po anulowaniu przesyłania artykułu.
  - *Nie* Po anulowaniu przesyłania artykułu użytkownik zostanie przekierowany na stronę określoną w polu *Przekierowanie po przesłaniu/anulowaniu*.

## Przykładowy zrzut ekranu strony frontowej

Ten zrzut ekranu przedstawia szablon strony frontowej Joomla **Cassiopeia** ze wszystkimi opcjami układu edycji ustawionymi na „Ukryj”.

![articles-create-article-frontend.png](../../../../pl/images/menu-items/articles/create-article/03-frontend.png)

## Wskazówki

Nieupoważniony użytkownik zwykle otrzyma błąd po wybraniu elementu menu *Utwórz artykuł*. Z tego powodu standardową praktyką jest nadanie elementowi menu poziomu dostępu do wyświetlania, który będzie widoczny wyłącznie dla użytkowników upoważnionych do dodawania artykułów.

*Przetłumaczone przez openai.com*