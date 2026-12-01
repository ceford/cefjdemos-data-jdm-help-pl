<!--
{
    "source": "https://docs.joomla.org/Help4.x:Menu_Item:_Iframe_Wrapper",
    "title": "Opakowanie IFrame",
    "description": " ",
    "author": ""
}
-->

## Opis

Typ elementu menu *Opakowanie IFrame* służy do tworzenia strony z osadzoną
zawartością przy użyciu IFrame, z możliwością kontrolowania rozmiaru, szerokości i wysokości ramki iframe.

### Wspólne elementy

Niektóre aspekty tej strony zostały opisane w osobnych artykułach pomocy:

* [Paski narzędzi](jdocmanual?article=help/common-elements/toolbars).
* [Karta Szczegóły](jdocmanual?article=help/menu-items-common/menu-item-details).
* [Karta Typ odnośnika](jdocmanual?article=help/menu-items-common/menu-item-link-type).
* [Karta Wyświetlanie strony](jdocmanual?article=help/menu-items-common/menu-item-page-display).
* [Karta Metadane](jdocmanual?article=help/menu-items-common/menu-item-metadata).
* [Karta Powiązania](jdocmanual?article=help/common-elements/edit-associations).
* [Karta Przypisanie modułów](jdocmanual?article=help/menu-items-common/menu-item-module-assignment).

## Jak uzyskać dostęp

Aby utworzyć nowy element menu Opakowanie IFrame:

- Wybierz **Menu → \[nazwa menu\]** z menu administratora
  (na przykład **Menu → Menu główne**). Następnie...
  - Wybierz przycisk **Utwórz** na pasku narzędzi. Następnie...
  - Wybierz przycisk wyboru typu elementu menu.
  - W oknie modalnym wybierz element Użytkownicy, aby otworzyć listę, a następnie
    wybierz element menu **Opakowanie IFrame**.

Aby edytować istniejący element menu *Opakowanie IFrame*:

- Wybierz jego tytuł na liście *Menu: Elementy*.

## Zrzut ekranu

![Karta szczegółów opakowania IFrame](../../../../pl/images/menu-items/wrapper/iframe-wrapper/01-details-tab.png)

## Pola formularza

### Karta Parametry paska przewijania

![Karta parametrów paska przewijania opakowania IFrame](../../../../pl/images/menu-items/wrapper/iframe-wrapper/02-scroll-bar-parameters-tab.png)

- **Szerokość** Szerokość okna IFrame. Wprowadź liczbę pikseli lub
  wartość procentową. Na przykład *550* oznacza 550 pikseli, a *75%* oznacza 75% szerokości
  kontenera `<main>`. Bezwzględna liczba pikseli może być większa niż
  szerokość kontenera i powodować problemy z układem. W razie wątpliwości spróbuj użyć wartości 100%.
- **Wysokość** Wysokość okna IFrame. Wprowadź liczbę pikseli. Na przykład
  *550* oznacza 550 pikseli.

### Karta Zaawansowane

![Karta zaawansowanych ustawień opakowania IFrame](../../../../pl/images/menu-items/wrapper/iframe-wrapper/03-advanced-tab.png)

- **Automatyczna wysokość** Automatycznie ustawia wysokość na wysokość zewnętrznej strony.
  *Uwaga* — będzie to działać tylko wtedy, gdy zewnętrzna strona znajduje się w **tej samej
  domenie**. Na przykład dla `http://www.example.com` zewnętrzny kod HTML musi
  znajdować się w głównej strukturze plików domeny `example.com`. Domeny podrzędne nie będą
  działać, ponieważ domena podrzędna jest uznawana za oddzielną domenę.
- **Automatyczne dodawanie** Automatycznie poprzedza adres internetowy prefiksem http://. Ta
  funkcja automatycznie wykryje adres URL i nie doda prefiksu http:// ani
  https://, jeśli jest już używany w adresie URL.
- **Leniwe ładowanie** ...

*Przetłumaczone przez openai.com*