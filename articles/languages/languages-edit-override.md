<!--
{
    "source": "https://docs.joomla.org/Help4.x:Languages:_Edit_Override",
    "title": "J\u0119zyki: Edycja nadpisania",
    "description": " ",
    "author": ""
}
-->

## Opis

W kodzie Joomla ciągi tekstowe, które mają być wyświetlane w interfejsie
użytkownika — zarówno w witrynie, jak i na zapleczu administracyjnym — są
wyrażane jako stałe ciągów. Na przykład ciąg *Twoja sesja wygasła. Zaloguj
się ponownie.* jest wyrażany jako `JLIB_ENVIRONMENT_SESSION_EXPIRED`. Ciąg
tekstowy można przetłumaczyć na dowolny język. Domyślnym językiem jest
brytyjska odmiana języka angielskiego. W instalacji Joomla znajdują się
tysiące takich ciągów.

Jeśli ciąg nie pasuje do Twojej witryny, możesz użyć funkcji nadpisywania
języka, aby zastąpić oryginał. Strona *Języki: Nadpisania* wyświetla listę
istniejących nadpisań, więc początkowo jest pusta.

### Typowe elementy

Niektóre aspekty tej strony zostały omówione w osobnych artykułach pomocy:

* [Paski narzędzi](jdocmanual?article=help/common-elements/toolbars).

## Jak uzyskać dostęp

- Wybierz **System → Panel zarządzania → Nadpisania języka**. Następnie...
  - Wybierz **Język i klienta** z listy rozwijanej. Następnie...
    - Wybierz przycisk **Nowy** na pasku narzędzi, aby utworzyć nowe nadpisanie.
      Lub...
    - Wybierz odnośnik stałej w kolumnie **Stała**, aby edytować istniejące nadpisanie.

## Zrzut ekranu

![Edycja nadpisania języka](../../../pl/images/languages/languages-edit-override/01-override-form.png)

## Pola formularza

### Prawy panel: Wyszukiwanie tekstu, który chcesz zmienić

- **Szukaj** Zacznij tutaj! Bardziej prawdopodobne jest, że znasz wartość
  (expired) niż stałą (`_EXPIRED`). W obu przypadkach wyszukiwanie
  nie rozróżnia wielkości liter i obejmuje częściowy ciąg.
- **Tekst wyszukiwania** Wprowadź tekst, którego chcesz szukać, i wybierz przycisk *Szukaj*.
- **Wyniki wyszukiwania** Lista ciągów zawierających wyszukiwany termin
  pojawi się w osobnym panelu wyników pod prawym panelem. Wybierz
  ten, którego szukasz. Stała i tekst zostaną skopiowane do
  *lewego panelu*, aby można było je zaktualizować i zapisać. 

### Lewy panel: Utwórz nowe nadpisanie lub edytuj to nadpisanie

- **Język** i **Lokalizacja** Zostały wybrane przed otwarciem tego
  formularza edycji i nie można ich zmienić.
- **Stała językowa** Jest to ciąg używany w kodzie przez
  programistę. Jeśli wartość nie istnieje w kodzie, ciąg ten
  nigdy nie zostanie użyty.
- **Tekst** W tym miejscu zastępujesz domyślny termin własną
  wersją.
- **Dla obu lokalizacji** Wybierz, aby zastosować nadpisanie zarówno w części front-endowej, jak i zapleczu.
- **Plik** Pokazuje, gdzie w systemie plików znajduje się plik
  nadpisania. Ta informacja może być potrzebna podczas rozwiązywania problemów.

*Przetłumaczone przez openai.com*