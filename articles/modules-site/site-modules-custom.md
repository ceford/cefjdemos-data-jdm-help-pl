<!--
{
    "source": "https://docs.joomla.org/Help4.x:Site_Modules:_Custom",
    "title": "Modu\u0142y: Niestandardowy",
    "description": " ",
    "author": ""
}
-->

## Opis

Typ modułu *Niestandardowy* umożliwia utworzenie samodzielnej jednostki HTML,
którą można umieścić w dowolnym prawidłowym miejscu na stronie.

Istnieje wiele przypadków, w których można chcieć umieścić dowolny kod HTML na
stronie internetowej. Na przykład można chcieć utworzyć mapę obrazów HTML lub
skopiować kod HTML z serwisu PayPal, Amazon albo innej witryny.

### Typowe elementy

Niektóre elementy tej strony zostały omówione w osobnych artykułach pomocy:

* [Paski narzędzi](jdocmanual?article=help/common-elements/toolbars).
* [Moduły: karta Moduły](jdocmanual?article=help/modules/modules-module-tab).
* [Moduły: karta Przypisanie do pozycji menu](jdocmanual?article=help/modules/modules-menu-assignment-tab).
* [Moduły: karta Zaawansowane](jdocmanual?article=help/modules/modules-advanced-tab).
* [Karta Uprawnienia](jdocmanual?article=help/common-elements/edit-permissions).

## Jak uzyskać dostęp

- Wybierz **System → Panel zarządzania → Moduły witryny** z menu
  administratora. Następnie...
  - Aby utworzyć nowy moduł: wybierz przycisk **Utwórz** z paska narzędzi. Następnie...
    - Wybierz wymagany typ modułu.
  - Aby edytować istniejący moduł:
    - Znajdź moduł na liście zainstalowanych modułów i wybierz
      odnośnik z jego tytułem w kolumnie **Tytuł**.

## Zrzut ekranu

![karta modułu niestandardowego](../../../pl/images/modules-site/site-modules-custom/01-module-tab.png)

## Pola formularza

- **Tytuł** Tytuł modułu. Jest to również tytuł wyświetlany
  dla modułu, zależnie od pola formularza *Pokaż tytuł*

### Karta Moduł

#### Lewy panel

- **Edytor** Filtry tekstu Joomla i edytor TinyMCE nie zezwalają na
  wprowadzanie niektórych znaczników HTML. 
  - Filtry tekstu można skonfigurować na karcie *Filtry tekstu*
    w konfiguracji globalnej. Na przykład domyślnie grupy użytkowników Gość, Publiczny i Zarejestrowany
    nie mogą wprowadzać kodu HTML w żadnych polach formularzy.
  - Filtry TinyMCE można skonfigurować we wtyczce tego edytora. Domyślnie blokują
    wprowadzanie znaczników script, applet i iframe.

### Karta Opcje

- **Przygotuj treść** Opcjonalnie przygotuj treść za pomocą wtyczek treści Joomla.
- **Wybierz obraz tła** Jeśli wybierzesz tutaj obraz, zostanie on
  automatycznie wstawiony jako styl inline dla otaczającego elementu div.

*Przetłumaczone przez openai.com*