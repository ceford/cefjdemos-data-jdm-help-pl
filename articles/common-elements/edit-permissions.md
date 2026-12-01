<!--
{
    "source": "https://docs.joomla.org/Help4.x:Edit_Permissions",
    "title": "Edytowanie uprawnie\u0144",
    "description": " ",
    "author": ""
}
-->

## Cel

Wiele rozszerzeń ma ekrany edycji z kartą Uprawnienia, która służy do zmiany
uprawnień przydzielonych grupom użytkowników. Liczba grup użytkowników może się
różnić, ponieważ można dodawać niestandardowe grupy użytkowników do specjalnych
celów. Liczba działań, które można zmieniać, również różni się w zależności od
rozszerzenia. Ten artykuł zawiera krótki opis ekranów uprawnień przeznaczonych
do takich specjalnych celów.

Wyobraźmy sobie użytkownika, który zajmuje się multimediami (obrazami i plikami),
ale nie może wykonywać żadnych innych zadań. Utworzono grupę o nazwie Oddjob
i przypisano ją do poziomu dostępu Specjalny. Utworzono również użytkownika o
nazwie Oddjob i przypisano go do grupy Oddjob.

Więcej szczegółowych informacji na temat grup użytkowników, poziomów dostępu i
uprawnień znajduje się w osobnym samouczku dotyczącym [kontroli dostępu](jdocmanual?article=user/users/access-control).

## Uprawnienia konfiguracji globalnej

W tym przykładzie użytkownikom z grupy Oddjob przyznano globalne
uprawnienie do logowania się do interfejsu administratora, ale nic więcej.

![Zrzut ekranu uprawnień](../../../pl/images/common-elements/edit-permissions/01-global-configuration-permissions-tab.png)

## Uprawnienia konfiguracji komponentu

Aby uzyskać dostęp do określonego komponentu, należy ustawić uprawnienia w opcjach
komponentu. W tym przykładzie są to opcje komponentu Media.

![Zrzut ekranu komponentu Media](../../../pl/images/common-elements/edit-permissions/02-media-options-permissions-tab.png)

Zauważysz, że ten komponent ma mniej dostępnych działań, a grupie Oddjob
zezwolono tylko na uprawnienia wystarczające do wykonania zadania.

Aby zmienić uprawnienia dla tego komponentu:

* Wybierz grupę, klikając jej tytuł znajdujący się po lewej stronie.<br>
    Znajdź żądane działanie.
    * Usuń. Użytkownicy mogą usunąć ten artykuł.
    * Edytuj. Użytkownicy mogą edytować ten artykuł.
    * Edytuj stan. Użytkownik może zmienić stan publikacji i powiązane informacje dotyczące tego artykułu.
* Wybierz żądane uprawnienie dla działania, które chcesz zmienić.
    * Dziedziczone. Dziedziczone przez użytkowników z tej grupy z konfiguracji globalnej, opcji artykułów lub kategorii artykułów.
    * Dozwolone. Dozwolone dla użytkowników z tej grupy. Uwaga: Jeśli to działanie ma ustawienie Odmów na jednym z wyższych poziomów, uprawnienie Dozwolone ustawione tutaj nie będzie obowiązywać. Ustawienia Odmów nie można zastąpić.
    * Odmów. Odmowa dla użytkowników z tej grupy.
* Kliknij przycisk Zapisz na pasku narzędzi u góry. Po odświeżeniu ekranu kolumna Obliczone ustawienie pokaże efektywne uprawnienie dla tej grupy i działania.

## Doświadczenie użytkownika

Po zalogowaniu użytkownik z grupy Oddjob zobaczy wszystkie moduły kokpitu strony głównej,
dla których ustawiono dostęp **Specjalny**, oraz odnośnik pozycji menu do komponentu Media.

![Kokpit strony głównej dla użytkownika Oddjob](../../../pl/images/common-elements/edit-permissions/03-home-dashboard-for-oddjob.png)

Ekran Media dla użytkownika Oddjob wygląda zgodnie z oczekiwaniami:

![Ekran Media dla użytkownika Oddjob](../../../pl/images/common-elements/edit-permissions/04-media-screen-for-oddjob.png)

*Przetłumaczone przez openai.com*

