<!--
{
    "source": "https://docs.joomla.org/Help5.x:Scheduled_Tasks",
    "title": "Zaplanowane zadania",
    "description": " ",
    "author": ""
}
-->

## Opis

Zaplanowane zadania służą do wykonywania rutynowych zadań konserwacyjnych witryny jako alternatywa dla zadań cron serwera. Zadania są definiowane we wtyczkach w grupie zadań. Dostępnych jest kilka wtyczek zadań, które mogą służyć jako przykłady do tworzenia innych wyspecjalizowanych zadań.

### Typowe elementy

Niektóre aspekty tej strony zostały omówione w osobnych artykułach pomocy:

* [Paski narzędzi](jdocmanual?article=help/common-elements/toolbars).
* [Filtry listy](jdocmanual?article=help/common-elements/list-filters).
* [Nagłówki kolumn listy](jdocmanual?article=help/common-elements/list-column-headers).
* [Paginacja listy](jdocmanual?article=help/common-elements/list-pagination).

## Jak uzyskać dostęp

Z menu administratora:

- Wybierz **System → Panel zarządzania → Zaplanowane zadania**

Początkowa lista zaplanowanych zadań zawiera trzy elementy.

## Zrzut ekranu

![lista zaplanowanych zadań](../../../pl/images/maintenance/scheduled-tasks/01-tasks-list.png)

## Nagłówki kolumn

Kolumny charakterystyczne dla zaplanowanych zadań:

- **Typ zadania** Zadania są tworzone na podstawie dostępnej listy typów.
- **Data ostatniego uruchomienia** Data i godzina ostatniego uruchomienia zadania.
- **Data następnego uruchomienia** Data i godzina następnego uruchomienia zadania.
- **Testuj zadanie** Przycisk umożliwiający ręczne uruchomienie zadania.
- **Priorytet zadania** Priorytet może być niski, normalny lub wysoki. Zadania o wyższym priorytecie mogą potencjalnie blokować zadania o niższym priorytecie.

## Historia wykonywania

Wybierz przycisk na pasku narzędzi, aby wyświetlić listę poszczególnych wykonań zadań. 

![lista historii wykonywania zadań](../../../pl/images/maintenance/scheduled-tasks/02-execution-history.png)

## Dostępne zadania

Poniższy zrzut ekranu przedstawia listę dostępnych zadań. Niektóre z nich mają charakter demonstracyjny, a niektóre są przydatne.

![Dostępne zaplanowane zadania](../../../pl/images/maintenance/scheduled-tasks/03-task-types.png)

Każde zadanie ma własne parametry związane z zadaniem, które powinny być oczywiste. Na przykład zadanie **Witryna offline** ma sens tylko wtedy, gdy w obszarze **Edycja zadania → Pola podstawowe → Reguła wykonywania** wybrano opcję **Wykonanie ręczne**.

*Przetłumaczone przez openai.com*