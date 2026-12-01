<!--
{
    "source": "https://docs.joomla.org/Help4.x:Templates:_Customise",
    "title": "Szablony: Dostosuj",
    "description": " ",
    "author": ""
}
-->

## Opis

Strona *Szablony: Dostosuj* służy do edytowania kodu źródłowego szablonu. Możesz 
tworzyć nadpisania dla plików PHP oraz tworzyć pliki user.css i user.js, aby dodawać
je do wersji systemowych. Możesz tworzyć szablony potomne, aby umożliwić edytowanie 
głównych plików szablonu z nadpisaniami.

## Jak uzyskać dostęp

- Wybierz **System → Panel szablonów → Szablony witryny** z menu
  administratora. Lub...
- Wybierz **System → Panel szablonów → Szablony zaplecza**
  z menu administratora. Następnie...
  - Wybierz nazwę szablonu z kolumny **Szablon**.

## Zrzut ekranu

Ekrany Szablony zaplecza i Szablony witryny używają tego samego układu. Tutaj
zilustrowano ekran Szablony witryny.

![karta edytora dostosowywania szablonu cassiopeia](../../../pl/images/templates/templates-customise/01-editor-tab.png)

## Pola formularza

### Karta Edytor

- Wybierz plik do edycji. Obszar edycji wyświetla tekst z wyróżnianiem składni
  dla większości typów plików.

### Karta Tworzenie nadpisań

![karta tworzenia nadpisań szablonu cassiopeia](../../../pl/images/templates/templates-customise/02-create-overrides-tab.png)

- Wybierz element do nadpisania. Elementy oznaczone pełną ikoną pliku otwierają się,
  ukazując listę elementów. Elementy oznaczone nałożonymi ikonami otwartej i wypełnionej strony
  tworzą nadpisanie natychmiast, bez pytania o potwierdzenie. Nadpisanie jest umieszczane
  w odpowiedniej lokalizacji. Wyświetlany jest komunikat potwierdzający, na przykład:
  *Utworzono nadpisanie w /templates/cassiopeia/html/mod_whosonline*.

### Karta Zaktualizowane pliki

![karta zaktualizowanych plików szablonu cassiopeia](../../../pl/images/templates/templates-customise/03-updated-files-tab.png)

Jeśli od czasu utworzenia nadpisań nie było aktualizacji szablonu, ta karta będzie zawierać prosty komunikat:

<div class="alert alert-success">
Nadpisane pliki są aktualne. W ostatniej aktualizacji rozszerzenia lub Joomla
nie wprowadzono żadnych zmian.
</div>

Jeśli wystąpiły aktualizacje, tabela wyświetli listę nadpisań, które
należy przejrzeć.

### Karta Opis szablonu

![karta opisu szablonu cassiopeia](../../../pl/images/templates/templates-customise/04-template-description-tab.png)

- **Miniatura i opis** Informacje o tym szablonie.

## Pasek narzędzi

Pamiętaj, że przyciski paska narzędzi zmieniają się po wybraniu pliku do edycji.

### Nie wybrano pliku

U góry strony zobaczysz pasek narzędzi przedstawiony na powyższym
zrzucie ekranu. Dostępne funkcje:

- **Utwórz szablon potomny** Wybierz, aby utworzyć kompletny nowy szablon
  potomny. Zostanie wyświetlony monit o podanie nowej nazwy szablonu potomnego. Dostępna jest
  również możliwość zamknięcia bez tworzenia nowego szablonu potomnego. Aby usunąć nowy szablon potomny:
  wybierz przycisk **Zamknij**, wybierz przycisk Style na pasku narzędzi listy Szablony,
  zaznacz pole wyboru szablonu nowego szablonu potomnego i wybierz Usuń na pasku narzędzi.
- **Podgląd szablonu** Wybierz, aby otworzyć domyślny widok witryny z użyciem tego
  szablonu.
- **Zarządzaj folderami** Wybierz, aby utworzyć nowy folder w hierarchii szablonu. Pojawi się
  wyskakujące okno. **Ważne:** przed utworzeniem nowego folderu wybierz folder, w którym
  ma się on pojawić.
- **Nowy plik** Wybierz, aby utworzyć nowy plik lub przesłać plik z komputera do hierarchii
  szablonu Joomla!. Pojawi się wyskakujące okno. **Ważne:** przed utworzeniem nowego pliku
  wybierz folder, w którym ma się on pojawić.
- **Sprawdź nadpisania** Aktywowane po wybraniu nadpisania na karcie
  *Nadpisania*. Dostępne opcje:
  - Oznacz jako sprawdzone
  - Oznacz jako niesprawdzone
  - Usuń rekord
- **Zamknij** Zamyka bieżący ekran i powraca do poprzedniego
  ekranu bez zapisywania wprowadzonych modyfikacji. Ta ikona paska narzędzi nie jest wyświetlana,
  jeśli tworzysz nowy element.
- **Pomoc** Otwiera ten ekran pomocy.

### Wybrano plik

- **Zapisz** Zapisuje element i pozostawia bieżący ekran.
- **Zapisz i zamknij** Zapisuje element i zamyka bieżący ekran.
- **Zmień nazwę pliku** Wybierz plik do edycji. Wybierz przycisk Zmień nazwę, aby
  wyświetlić monit o podanie nowej nazwy.
- **Usuń plik** Zostanie wyświetlony monit o potwierdzenie lub anulowanie.
- **Sprawdź nadpisania** Aktywowane po wybraniu nadpisania na karcie
  *Nadpisania*.
- **Zamknij plik** Zamyka otwarty plik i powraca do karty Edytor.
- **Pomoc** Otwiera ten ekran pomocy.

## Wskazówki

- Przed edytowaniem pliku HTML i CSS szablonu warto utworzyć kopię zapasową edytowanego
  pliku. Możesz również edytować te pliki poza Joomla!, używając wybranego edytora
  HTML lub CSS.

*Przetłumaczone przez openai.com*