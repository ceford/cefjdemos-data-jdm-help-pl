<!--
{
    "source": "https://docs.joomla.org/Help4.x:Plugins:_Name_of_Plugin",
    "title": "Wtyczki: Nazwa wtyczki",
    "description": " ",
    "author": ""
}
-->

## Opis

Strona *Wtyczki* zapewnia dostęp do edytowania szczegółów i opcji wszystkich
wtyczek. Wspólne opcje dla wszystkich wtyczek znajdują się w prawej
części opisanej poniżej *karty Wtyczki*.

### Grupy wtyczek

Dostępnych jest wiele podstawowych wtyczek. Są tutaj wymienione według
grup wraz z odnośnikami do oddzielnej dokumentacji:

* [Grupa dziennika działań.](jdocmanual?article=help/plugins/plugin-group-action-logs) (1 wtyczka)
* [Grupa uwierzytelniania API.](jdocmanual?article=help/plugins/plugin-group-api-authentication) (2 wtyczki)
* [Grupa uwierzytelniania.](jdocmanual?article=help/plugins/plugin-group-authentication) (3 wtyczki)
* [Grupa zachowania.](jdocmanual?article=help/plugins/plugin-group-behavior) (3 wtyczki)
* [Grupa treści.](jdocmanual?article=help/plugins/plugin-group-content) (10 wtyczek)
* [Grupa edytorów.](jdocmanual?article=help/plugins/plugin-group-editors) (3 wtyczki)
* [Grupa dodatkowych przycisków edytora.](jdocmanual?article=help/plugins/plugin-group-editors-xtd) (8 wtyczek)
* [Grupa rozszerzeń.](jdocmanual?article=help/plugins/plugin-group-extensions) (3 wtyczki)
* [Grupa pól.](jdocmanual?article=help/plugins/plugin-group-fields) (16 wtyczek)
* [Grupa systemu plików.](jdocmanual?article=help/plugins/plugin-group-filesystem) (1 wtyczka)
* [Grupa wyszukiwarki.](jdocmanual?article=help/plugins/plugin-group-finder) (5 wtyczek)
* [Grupa instalatora.](jdocmanual?article=help/plugins/plugin-group-installer) (5 wtyczek)
* [Grupa działań multimediów.](jdocmanual?article=help/plugins/plugin-group-media-action) (3 wtyczki)
* Grupa uwierzytelniania wieloskładnikowego (5 wtyczek)
* [Grupa prywatności.](jdocmanual?article=help/plugins/plugin-group-privacy) (6 wtyczek)
* [Grupa szybkich ikon.](jdocmanual?article=help/plugins/plugin-group-quickicon) (7 wtyczek)
* [Grupa przykładowych danych.](jdocmanual?article=help/plugins/plugin-group-sampledata) (2 wtyczki, 3 wtyczki w instalacjach deweloperskich)
* Grupa Schema.org (9 wtyczek)
* [Grupa systemowa.](jdocmanual?article=help/plugins/plugin-group-system) (24 wtyczki)
* Grupa zadań (9 wtyczek)
* [Grupa użytkowników.](jdocmanual?article=help/plugins/plugin-group-user) (5 wtyczek)
* [Grupa usług internetowych.](jdocmanual?article=help/plugins/plugin-group-web-services) (17 wtyczek)
* [Grupa przepływu pracy.](jdocmanual?article=help/plugins/plugin-group-workflow) (3 wtyczki)

Pełna lista wtyczek jest dostępna w
[jednej długiej liście](https://docs.joomla.org/Chunk4x:List_of_Plugins).

### Wspólne elementy

Niektóre elementy tej strony zostały omówione w oddzielnych artykułach pomocy:

* [Paski narzędzi](jdocmanual?article=help/common-elements/toolbars).

## Jak uzyskać dostęp

Z menu administratora:

- Wybierz **Pulpit główny → Wtyczki** lub...
- Wybierz **System → Panel zarządzania → Wtyczki**, a następnie...
  - Wybierz nazwę wtyczki na liście wtyczek.

## Zrzut ekranu

![Karta wtyczki Wtyczki](../../../pl/images/plugins/plugins-name-of-plugin/01-plugin-tab.png)

## Pola formularza

### Karta wtyczki

#### Lewy panel

**Tytuł wtyczki** ustawiony jako nagłówek `<h2>`.

**type/file** ustawione jako *znaczniki* ułatwiają odnalezienie plików wtyczki w kodzie źródłowym.

**Opis** Krótki opis działania tej wtyczki. Nie można go
zmienić, ponieważ jest określony przez autora wtyczki. Może być pusty, jeśli
autor nie określił opisu wtyczki.

Jeśli wtyczka ma konfigurowalne opcje, pojawią się tutaj. Wiele wtyczek
nie ma konfigurowalnych opcji.

#### Prawy panel

Prawy panel jest taki sam dla wszystkich wtyczek i zawiera następujące
pola:

- **Status** Określa, czy element jest włączony.
- **Dostęp** Poziomy *dostępu* użytkowników dla tej wtyczki.
- **Kolejność** Lista rozwijana wtyczek tego samego typu. Lista
  wtyczek jest uporządkowana według ich bieżącej kolejności. Możesz zmienić
  kolejność tej wtyczki względem innych wtyczek, wybierając z listy rozwijanej
  wtyczkę, pod którą ta wtyczka ma się znajdować.
- **Typ wtyczki** Typ wtyczki. Tej wartości nie można zmienić.
- **Plik wtyczki** Nazwa pliku wtyczki. Każda wtyczka ma dwa
  pliki o tej nazwie. Jeden ma rozszerzenie „.php”, a drugi
  ma rozszerzenie „.xml”.

## Wskazówki

- Konfigurowalne ustawienia wtyczek są określane jako *Opcje*. W dokumentacji pomocy
  i samouczkach możesz spotkać zamienne użycie terminów *Opcje* i *Parametry*.

*Przetłumaczone przez openai.com*