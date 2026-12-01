<!--
{
    "source": "https://docs.joomla.org/Help6.x:List_Pagination",
    "title": "Paginacja list",
    "description": " ",
    "author": ""
}
-->

## Cel¶

Większość komponentów ma widoki list wyświetlające elementy z bazy danych. Może
ich być setki, być może tysiące, a nawet miliony. Domyślny *Limit listy* — liczba
elementów wyświetlanych na stronie wyników — wynosi zwykle 20.
Pod każdą stroną wyników, jeśli liczba wyników przekracza bieżący limit,
znajduje się pasek *Paginacji*:

![Pasek paginacji listy artykułów](../../../pl/images/common-elements/list-pagination/01-articles-list-pagination-bar.png)

Po wybraniu pierwszego numeru na pasku paginacji na liście zostanie wyświetlonych
pierwszych 20 wyników lub dowolna liczba wyników, na którą ustawiono Limit listy.
Wybierz następny numer lub ikonę Dalej
(<span class="icon-angle-right"></span>), aby przejść do następnej strony elementów.

Maksymalna liczba stron wyświetlanych na jednym pasku paginacji wynosi 10.
Jednak numery stron poniżej i powyżej bieżącej strony są wyświetlane, aby
ułatwić przechodzenie o jedną stronę do przodu lub do tyłu.

Oto zrzut ekranu listy dodatków po przejściu do strony 10, z
Limitem listy ustawionym na 5:

![Pasek paginacji listy dodatków](../../../pl/images/common-elements/list-pagination/02-plugins-list-pagination-bar.png)

### Ikony

* <span class="icon-angle-double-left"></span> Przejdź do *Pierwszej* strony.
* <span class="icon-angle-left"></span> Przejdź do *Poprzedniej* strony.
* <span class="icon-angle-right"></span> Przejdź do *Następnej* strony.
* <span class="icon-angle-double-right"></span> Przejdź do *Ostatniej* strony

Na pierwszej stronie ikony *Pierwsza* strona i *Poprzednia* strona są wyłączone. Na
ostatniej stronie ikony *Następna* strona i *Ostatnia* strona są wyłączone.

*Przetłumaczone przez openai.com*