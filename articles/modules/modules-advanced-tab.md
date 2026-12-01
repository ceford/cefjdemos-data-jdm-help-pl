<!--
{
    "source": "https://docs.joomla.org/Help6.x:Modules_Advanced_Tab",
    "title": "Modu\u0142y: Karta zaawansowane",
    "description": " ",
    "author": ""
}
-->

## Opis

Karta „Moduł: Zaawansowane” jest używana, z niewielkimi różnicami, we wszystkich formularzach edycji modułów.

## Zrzut ekranu

![Karta zaawansowane modułu](../../../en/images/modules/modules-advanced-tab/01-advanced-tab.png)

## Pola formularza

### Karta zaawansowane

- **Układ** Jeśli zdefiniowano jeden lub więcej alternatywnych układów dla modułu w szablonie lub w rdzeniu Joomla!, można wybrać układ, który ma być używany przez ten moduł.
- **Klasa modułu** Sufiks dodawany do klasy CSS modułu. Umożliwia to tworzenie niestandardowych stylów CSS, które będą stosowane tylko do tego modułu. Następnie należy zmodyfikować plik `user.css` szablonu, aby zastosować styl do tej nowej klasy. Wprowadź ten parametr ze spacją na początku, aby utworzyć nową klasę CSS dla tego modułu. Wprowadź parametr bez spacji na początku, aby zmienić nazwę klasy CSS tego modułu.
- **Automatyczny tytuł** Występuje w niektórych modułach, aby ...
- **Buforowanie** Użyj ustawienia globalnego/Nie buforuj. Określa, czy zawartość tego modułu ma być buforowana. Ustawienie *Użyj ustawienia globalnego* powoduje użycie ustawień buforowania ze strony konfiguracji globalnej.
- **Czas buforowania** Liczba sekund, przez które element ma być lokalnie buforowany. Można bezpiecznie pozostawić wartość domyślną.
- **Styl modułu** Tej opcji można użyć, aby zastąpić styl szablonu dla jego pozycji.
- **Znacznik modułu** Znacznik HTML, w którym ma zostać umieszczony moduł. Domyślnie jest to znacznik `div`, ale można również użyć innych elementów HTML5.
- **Rozmiar Bootstrap** (Wartości od 0 do 12) Umożliwia wybranie szerokości modułu za pomocą elementu span wbudowanego w Bootstrap.
- **Znacznik nagłówka** Znacznik HTML używany dla nagłówka lub tytułu modułu. Może to być znacznik `h1`, `h2`, `h3`, `h4`, `h5`, `h6` lub `p`. Należy pamiętać, że trzeba użyć stylu modułu (chrome) HTML5 albo dodać niestandardowe style modułu w `<mytemplate>/html/modules.php`.
- **Klasa nagłówka** W tym miejscu można dodać opcjonalne klasy CSS do elementu nagłówka lub tytułu modułu.

*Przetłumaczone przez openai.com*