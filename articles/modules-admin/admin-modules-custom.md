<!--
{
    "source": "https://docs.joomla.org/Help4.x:Admin_Modules:_Custom",
    "title": "Modu\u0142y: Niestandardowy",
    "description": " ",
    "author": ""
}
-->

## Opis

Typ modułu *Niestandardowy* umożliwia utworzenie samodzielnej
jednostki HTML, a następnie umieszczenie jej w dowolnym prawidłowym miejscu na stronie.

Istnieje wiele przypadków, w których w interfejsie administratora może być wyświetlany dowolny kod HTML. Na przykład tymczasowy komunikat systemowy może być wyświetlany
u góry wszystkich stron administratora (pozycja th customtop). Dodatkowe style
mogą być wymagane na karcie Zaawansowane.

### Wspólne elementy

Niektóre elementy tej strony zostały opisane w osobnych artykułach pomocy:

* [Paski narzędzi](jdocmanual?article=help/common-elements/toolbars).
* [Moduły: karta Moduł](jdocmanual?article=help/modules/modules-module-tab).
* [Moduły: karta Zaawansowane](jdocmanual?article=help/modules/modules-advanced-tab).
* [Karta Uprawnienia](jdocmanual?article=help/common-elements/edit-permissions).

## Jak uzyskać dostęp

- W menu administratora wybierz **System → Panel zarządzania → Moduły administratora**.
  Następnie...
  - Aby utworzyć nowy moduł: wybierz przycisk **Utwórz** na pasku narzędzi.
    Następnie...
    - Wybierz wymagany typ modułu.
  - Aby edytować istniejący moduł:
    - Znajdź moduł na liście zainstalowanych modułów i wybierz
      odnośnik z jego tytułem w kolumnie **Tytuł**.

## Zrzut ekranu

![modules articles latest tab](../../../pl/images/modules-admin/admin-modules-custom/01-module-tab.png)

## Pola formularza

- **Tytuł** Tytuł modułu. Jest to również tytuł wyświetlany
  dla modułu, zależnie od pola formularza *Pokaż tytuł*

### Karta Moduł

#### Lewy panel

- **Edytor** Filtry tekstu Joomla i edytor TinyMCE nie pozwalają na wprowadzanie
  niektórych znaczników HTML.
  - Filtry tekstu można skonfigurować na karcie *Filtry tekstu*
    w konfiguracji globalnej. Na przykład domyślnie grupy użytkowników Gość, Publiczni i Zarejestrowani
    nie mogą wprowadzać żadnego kodu HTML w żadnych polach formularza.
  - Filtry TinyMCE można skonfigurować w jego dodatku. Domyślnie nie zezwala on na
    wprowadzanie znaczników script, applet i iframe.

*Przetłumaczone przez openai.com*