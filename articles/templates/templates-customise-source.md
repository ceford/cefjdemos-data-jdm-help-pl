<!--
{
    "source": "https://docs.joomla.org/Help4.x:Templates:_Customise_Source",
    "title": "Szablony: Dostosuj \u017ar\u00f3d\u0142o",
    "description": " ",
    "author": ""
}
-->

<div class="alert alert-warning">
Ta strona pojawia się w indeksie stron pomocy, ale nie jest używana za pośrednictwem przycisku Pomoc.
Jest to błąd, który prawdopodobnie zostanie poprawiony.
</div>

## Opis

Na stronie *Szablony: Dostosuj źródło* edytuje się kod źródłowy plików
szablonów. Udostępnia ona interfejs zwykłego tekstu do edycji plików szablonów.
Składnia programowania HTML i PHP jest wyróżniana, aby ułatwić odczytywanie
plików kodu źródłowego. Na pasku tytułu pojawia się słowo *Źródło* jako nazwa
szablonu, na przykład *(Cassiopeia)*.

## Jak uzyskać dostęp

- W menu administratora wybierz **System → Panel szablonów → Szablony witryny**. Lub...
- W menu administratora wybierz **System → Panel szablonów → Szablony administratora**. Następnie...
  - Wybierz nazwę szablonu w kolumnie **Szablony**. Następnie...
    - Na karcie Edytor wybierz plik do edycji.

## Zrzut ekranu

![Karta edytora dostosowywania Cassiopeia szablonów](../../../pl/images/templates/templates-customise-source/01-editor-tab.png)

## Pola formularza

### Karta Edytor

- Wybierz plik do edycji. Obszar edycji wyświetla tekst z wyróżnioną składnią
  dla większości typów plików.

### Karta Tworzenie nadpisań

- Wybierz element, który ma zostać nadpisany. Jeśli zostanie wybrany folder, zostanie on rozwinięty w celu wyświetlenia
  listy plików. Jeśli zostanie wybrany plik, zostanie on natychmiast skopiowany do folderu html
  bez pytania o potwierdzenie. Nadpisanie zostanie umieszczone we
  właściwej lokalizacji. Zostanie wyświetlony komunikat potwierdzający, na przykład:
  *Nadpisanie utworzone w /templates/cassiopeia/html/mod_whosonline*.

### Karta Zaktualizowane pliki

Jeśli od czasu utworzenia nadpisań nie było aktualizacji szablonu, karta ta będzie zawierać prosty komunikat:

- **Uwaga** Nadpisane pliki są aktualne. Nic nie zostało zmienione
  podczas ostatniej aktualizacji rozszerzenia lub Joomla.

Jeśli wystąpiły aktualizacje, tabela wyświetli listę nadpisań,
które należy przejrzeć.

### Karta Opis szablonu

- **Miniatura i opis** Informacje o tym szablonie.

## Pasek narzędzi

Ikony paska narzędzi zmieniają się w zależności od wykonywanej czynności. Możesz zobaczyć:

- **Zapisz** Zapisuje element i pozostaje na bieżącym ekranie.
- **Zapisz i zamknij** Zapisuje element i zamyka bieżący ekran.
- **Kopiuj szablon** Kopiuje bieżący szablon. W oknie dialogowym pojawi się prośba
  o podanie nowej nazwy.
- **Podgląd szablonu** Wybierz, aby otworzyć witrynę w nowej karcie przeglądarki.
- **Zarządzaj folderami** Umożliwia tworzenie i usuwanie folderów szablonów
  za pomocą okna dialogowego.
- **Nowy plik** Umożliwia przesłanie pliku z komputera do
  struktury plików szablonu za pomocą okna dialogowego.
- **Zmień nazwę pliku** Wybierz plik do edycji. Wybierz przycisk Zmień nazwę,
  aby wyświetlić prośbę o podanie nowej nazwy.
- **Usuń plik** Zostanie wyświetlona prośba o potwierdzenie lub anulowanie.
- **Zamknij plik** Zamyka otwarty plik i powraca do karty Edytor.
- **Pomoc** Otwiera ten ekran pomocy.

## Wskazówki

- Ważne: Nie usuwaj domyślnych plików szablonu za pomocą FTP, ponieważ
  powoduje to błąd zarówno w części frontowej, jak i administracyjnej.
- Przed edycją pliku HTML i CSS szablonu warto
  utworzyć kopię zapasową edytowanego pliku. Możesz również edytować
  te pliki poza Joomla!, korzystając z wybranego edytora HTML lub CSS.

*Przetłumaczone przez openai.com*