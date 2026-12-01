<!--
{
    "source": "https://docs.joomla.org/Help4.x:Users:_Edit_Viewing_Access_Level",
    "title": "U\u017cytkownicy: Edycja poziomu dost\u0119pu do wy\u015bwietlania",
    "description": " ",
    "author": ""
}
-->

## Opis

Poziomy dostępu określają, którzy użytkownicy mogą wyświetlać poszczególne zasoby w witrynie.
Zasoby obejmują pozycje menu, moduły, kategorie i elementy komponentów
(artykuły, kontakty i tak dalej). Każdy zasób w witrynie jest przypisany do
jednego poziomu dostępu. Grupy użytkowników są również przypisywane do poszczególnych poziomów dostępu.

Jeśli użytkownik jest członkiem grupy, która z kolei ma uprawnienia do
danego poziomu dostępu, użytkownik ten może wyświetlać wszystkie zasoby przypisane do tego
poziomu dostępu. Należy pamiętać, że grupy użytkowników można
organizować w hierarchię nadrzędny-podrzędny. W takim przypadku grupa podrzędna ma
dostęp do wszystkich poziomów dostępu, do których ma dostęp grupa nadrzędna. Nie ma więc
potrzeby przypisywania grupie podrzędnej dostępu do poziomów, do których jej grupa nadrzędna ma już dostęp.

### Wspólne elementy

Niektóre elementy tej strony zostały opisane w osobnych artykułach pomocy:

* [Paski narzędzi](jdocmanual?article=help/common-elements/toolbars).

## Jak uzyskać dostęp

- Wybierz **Użytkownicy → Poziomy dostępu** z menu administratora.
  Następnie...
  - Wybierz łącze w kolumnie **Nazwa poziomu**, aby edytować istniejący poziom. Lub...
  - Wybierz przycisk Nowy, aby utworzyć nowy poziom dostępu.

## Zrzut ekranu

![użytkownicy wyświetlający poziomy dostępu](../../../pl/images/users/users-edit-viewing-access-level/01-details-tab.png)

### Karta Szczegóły poziomu

- **Tytuł poziomu** Wprowadź tytuł tego poziomu dostępu.
- **Grupy użytkowników z dostępem do wyświetlania** Zaznacz dowolną grupę, aby przyznać jej
  ten poziom dostępu.

### Karta Grupy użytkowników z dostępem do wyświetlania

![użytkownicy wyświetlający poziomy dostępu](../../../en/images/users/users-edit-viewing-access-level/02-ugwva-tab.png)

Zaznacz pole wyboru, aby dodać grupę użytkowników do poziomu wyświetlania. W
przedstawionym przykładzie wszystkie grupy są podrzędne wobec grupy Public, więc nie ma potrzeby
zaznaczania żadnej z grup podrzędnych. Dziedziczą one uprawnienia dostępu grupy Public.
Tej funkcji należy używać wyłącznie w przypadku grup niestandardowych!

## Wskazówki

- Jeśli dodasz nową grupę, może być konieczne edytowanie wszystkich poziomów dostępu, do
  których ta grupa powinna mieć dostęp.

*Przetłumaczone przez openai.com*