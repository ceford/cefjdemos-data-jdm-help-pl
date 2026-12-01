<!--
{
    "source": "https://docs.joomla.org/Help4.x:Site_Modules:_Language_Switcher",
    "title": "Modu\u0142y: Prze\u0142\u0105cznik j\u0119zyka",
    "description": " ",
    "author": ""
}
-->

## Opis

Typ modułu *Przełącznik języka* umożliwia przełączanie między
dostępnymi językami treści. Wybranie języka przeniesie Cię na
odpowiadającą mu stronę.

### Typowe elementy

Niektóre elementy tej strony zostały opisane w osobnych artykułach pomocy:

* [Paski narzędzi](jdocmanual?article=help/common-elements/toolbars).
* [Moduły: karta Moduły](jdocmanual?article=help/modules/modules-module-tab).
* [Moduły: karta Przypisanie do pozycji menu](jdocmanual?article=help/modules/modules-menu-assignment-tab).
* [Moduły: karta Zaawansowane](jdocmanual?article=help/modules/modules-advanced-tab).
* [Karta Uprawnienia](jdocmanual?article=help/common-elements/edit-permissions).

## Jak uzyskać dostęp

- Wybierz **System → Panel zarządzania → Moduły witryny** z
  menu administratora. Następnie...
  - Aby utworzyć nowy moduł: wybierz przycisk **Nowy** z paska narzędzi. Następnie...
    - Wybierz wymagany typ modułu.
  - Aby edytować istniejący moduł:
    - Znajdź moduł na liście zainstalowanych modułów i wybierz
      łącze tytułu w kolumnie **Tytuł**.

## Zrzut ekranu

![karta modułu przełącznika języka](../../../pl/images/modules-site/site-modules-language-switcher/01-module-tab.png)

## Pola formularza

- **Tytuł** Tytuł modułu. Jest to również tytuł wyświetlany
  dla modułu, zależnie od pola formularza *Pokaż tytuł*

### Karta Moduł

#### Lewy panel

- **Tekst przed** Tekst lub kod HTML wyświetlany nad
  przełącznikiem języka.
- **Tekst po** Tekst lub kod HTML wyświetlany pod
  przełącznikiem języka.
- **Użyj listy rozwijanej** Trzy poniższe elementy zmieniają się dla wartości *Tak* i *Nie*
  - **Nie**
    - **Użyj flag obrazkowych** Jeśli ustawiono *Tak*, wybór języka jest wyświetlany jako 
    flagi obrazkowe. W przeciwnym razie używane są natywne nazwy języków treści. Jeśli ustawiono
    *Nie*, pojawia się dodatkowe pole: **Pełne nazwy języków**, które wyświetla
    wielkimi literami dwuznakowy kod języka dla każdego języka.
    - **Aktywny język** Określa, czy aktywny język ma być wyświetlany.
    Jeśli jest wyświetlany, do elementu zostanie dodana klasa `lang-active`.
    - **Wyświetlanie poziome** Domyślnie ustawione na *Tak*, czyli tworzy
    poziomą listę. Ustaw *Nie*, aby utworzyć listę pionową.
  - **Tak** Element *Aktywny język* jest wyświetlany jako wybrany.
    - **Użyj flag dla listy rozwijanej** Jeśli ustawiono *Tak*, flaga języka jest umieszczana
      przed nazwą języka na liście rozwijanej. 
    - **Pełne nazwy języków** Jeśli ustawiono *Nie*, wyświetlany jest wielkimi literami 
      dwuznakowy kod języka dla każdego języka.
    - **Aktywny język** Nie ma wpływu na listę rozwijaną.

*Przetłumaczone przez openai.com*