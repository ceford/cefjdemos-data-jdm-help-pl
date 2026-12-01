<!--
{
    "source": "https://docs.joomla.org/Help4.x:Users:_Groups",
    "title": "U\u017cytkownicy: Grupy",
    "description": " ",
    "author": ""
}
-->

## Opis

Grupy użytkowników określają, jakie działania użytkownik może wykonywać w witrynie. Działania
obejmują między innymi wyświetlanie artykułu, tworzenie artykułu, zmienianie
opcji komponentu lub logowanie się. Administrator witryny przypisuje
uprawnienia do różnych działań każdej grupie. Uprawnienia do działań mogą
być przypisywane w różnych miejscach hierarchii komponentów, na przykład
w konfiguracji globalnej, opcjach komponentu lub opcjach modułu. Jeśli grupa użytkowników
nie ma uprawnień do danego działania, użytkownik należący do tej grupy
nie może go wykonać.

Kontrola dostępu do wyświetlania jest realizowana za pomocą **poziomów dostępu**,
do których przypisano jedną lub więcej grup użytkowników. Zasobom, takim jak artykuły,
pozycje menu lub moduły, przypisuje się poziom dostępu. Użytkownik należący do
grupy przypisanej do określonego poziomu dostępu może wyświetlać każdy zasób
przypisany do tego poziomu dostępu.

Grupy użytkowników można uporządkować w hierarchii, w której wszystkie grupy podrzędne
dziedziczą uprawnienia do działań i poziomy dostępu grupy nadrzędnej. Jeśli
funkcja ta jest używana rozsądnie, może zaoszczędzić dużo czasu, ponieważ pozwala uniknąć
powielania ustawień systemu zabezpieczeń witryny.

Strona *Użytkownicy: Grupy* wyświetla bieżące grupy użytkowników w hierarchii. Można jej
używać do tworzenia nowych grup użytkowników i usuwania grup, które nie są już potrzebne.
Nie usuwaj żadnej z domyślnych grup użytkowników!

### Elementy wspólne

Niektóre elementy tej strony zostały omówione w osobnych artykułach pomocy:

* [Paski narzędzi](jdocmanual?article=help/common-elements/toolbars).
* [Filtry listy](jdocmanual?article=help/common-elements/list-filters).
* [Nagłówki kolumn listy](jdocmanual?article=help/common-elements/list-column-headers).
* [Paginacja listy](jdocmanual?article=help/common-elements/list-pagination).

## Jak uzyskać dostęp

- Wybierz **Użytkownicy → Grupy** z menu administratora.

## Zrzut ekranu

![grupy użytkowników](../../../pl/images/users/users-groups/01-groups-list.png)

## Wskazówki

- Wybierz nazwę grupy, aby edytować jej właściwości.
- Wybierz ikonę uprawnień, aby przejrzeć uprawnienia grupy do uzyskiwania dostępu do każdego
  zasobu. Jest to często używane do diagnozowania problemów z uprawnieniami dostępu.
- Wybierz liczbę włączonych użytkowników, aby wyświetlić listę włączonych użytkowników w tej grupie.
- Wybierz liczbę zablokowanych użytkowników, aby wyświetlić listę zablokowanych użytkowników w tej grupie.

*Przetłumaczone przez openai.com*