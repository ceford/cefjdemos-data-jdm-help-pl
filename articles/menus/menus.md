<!--
{
    "source": "https://docs.joomla.org/Help4.x:Menus",
    "title": "Menu: Wprowadzenie",
    "description": " ",
    "author": ""
}
-->

## Opis

Menu umożliwiają użytkownikowi nawigowanie po witrynie. Menu jest obiektem,
który zawiera co najmniej jedną pozycję menu. Każda pozycja menu wskazuje na
logiczną stronę w witrynie. Do umieszczenia menu na stronie wymagany jest moduł
menu. Jedno menu może mieć więcej niż jeden moduł. Na przykład jeden
moduł może wyświetlać tylko pozycje menu pierwszego poziomu, a drugi moduł
może wyświetlać pozycje menu poziomu 2.

Strona *Menu* zawiera przegląd menu dostępnych w witrynie Joomla.
Obejmuje to szczegóły dotyczące liczby opublikowanych, nieopublikowanych i usuniętych
pozycji każdego menu oraz nazwy powiązanych modułów.

Proces dodawania menu do witryny zwykle wygląda następująco:

1.  Utwórz nowe menu (za pomocą tej strony).
2.  Utwórz co najmniej jedną nową pozycję menu. Każda pozycja menu będzie
    mieć określony typ pozycji menu.
3.  Utwórz co najmniej jeden moduł menu, aby wyświetlać menu w witrynie.
    - Wybierz pozycje menu (strony), na których będzie wyświetlany moduł.

### Elementy wspólne

Niektóre elementy tej strony zostały omówione w osobnych artykułach pomocy:

* [Paski narzędzi](jdocmanual?article=help/common-elements/toolbars).
* [Filtry list](jdocmanual?article=help/common-elements/list-filters).
* [Nagłówki kolumn listy](jdocmanual?article=help/common-elements/list-column-headers).
* [Sortowanie elementów listy](jdocmanual?article=help/common-elements/list-ordering).
* [Paginacja listy](jdocmanual?article=help/common-elements/list-pagination).

## Jak uzyskać dostęp

- W menu administratora wybierz **Menu → Zarządzaj**.

## Zrzut ekranu

![lista menu](../../../pl/images/menus/menus/01-menus-list.png)

## Nagłówki kolumn

- **Tytuł** Nazwa menu.
- **Pozycje menu** Łącze do pozycji menu danego menu.
- **# Opublikowane** Liczba opublikowanych pozycji menu w tym menu.
- **# Nieopublikowane** Liczba nieopublikowanych pozycji menu w tym menu.
- **# Usunięte** Liczba usuniętych pozycji menu w tym menu.
- **Powiązane moduły** Lista rozwijana pokazuje nazwę, poziom dostępu i pozycję szablonu
  dowolnych modułów menu powiązanych z menu.

## Wskazówki

- Ponumerowane przyciski prowadzą do przefiltrowanej listy pozycji menu dla tego menu.
- Menu powinno mieć krótki, opisowy tytuł odpowiedni do użycia na listach i
  listach rozwijanych.
- *Opis* jest przydatnym przypomnieniem celu, w jakim menu
  zostało utworzone.
- Jeśli menu nie ma powiązanych modułów, przycisk w kolumnie *Powiązane moduły*
  jest łączem do okna dialogowego *Dodaj moduł dla tego menu*.
- Jeśli usuniesz istniejące menu, pamiętaj, że wszystkie pozycje menu
  należące do tego menu również zostaną usunięte. Zostanie wyświetlony komunikat ostrzegawczy:

  **Czy na pewno chcesz usunąć te menu? Potwierdzenie spowoduje usunięcie
  wybranych typów menu, wszystkich ich pozycji menu oraz powiązanych modułów menu.**
- Menu główne zawiera domyślną pozycję menu witryny. **Nie należy go
  usuwać**! Domyślna pozycja menu określa stronę wyświetlaną podczas
  odwiedzania adresu URL domeny witryny, takiego jak `www.example.com`. Witryna nie będzie
  działać po jej usunięciu. Zwykle jest to pozycja menu *Strona główna*, ale można
  ustawić dowolną pozycję menu, w tym pozycję menu w ukrytym menu. Jeśli domyślna
  pozycja menu zostanie zmieniona, upewnij się, że ta pozycja menu również nie zostanie usunięta!

*Przetłumaczone przez openai.com*