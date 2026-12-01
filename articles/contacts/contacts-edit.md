<!--
{
    "source": "https://docs.joomla.org/Help5.x:Contacts:_Edit",
    "title": "Kontakty: Edycja",
    "description": " ",
    "author": ""
}
-->

## Opis

*Formularz edycji kontaktu* służy do dodawania nowego kontaktu lub edycji istniejącego kontaktu.

**Uwaga:** Jeśli kontakt ma pozycję menu, ustawienia menu kontaktu zastępują niektóre ustawienia dostępne tutaj. Zachowaj ostrożność, aby przez pomyłkę nie ujawnić danych osobowych!

### Elementy wspólne

Niektóre aspekty tej strony zostały omówione w oddzielnych artykułach pomocy:

* [Paski narzędzi](jdocmanual?article=help/common-elements/toolbars).
* [Karta schematu](jdocmanual?article=help/common-elements/edit-schema).
* [Karta publikowania](jdocmanual?article=help/common-elements/edit-publishing).
* [Karta powiązań](jdocmanual?article=help/common-elements/edit-associations).
* [Wyskakujące okno historii wersji](jdocmanual?article=help/common-elements/edit-version-history).

## Jak uzyskać dostęp

- W menu administratora wybierz **Komponenty → Kontakty → Kontakty**.
- Aby **dodać** nowy kontakt:
  - Wybierz przycisk **Nowy** na pasku narzędzi.
- Aby **edytować** istniejący kontakt:
  - Wybierz tytuł kontaktu w kolumnie **Tytuł**.

## Zrzut ekranu

![Karta edycji kontaktu](../../../pl/images/contacts/contacts-edit/01-contact-tab.png)

## Pola formularza

W tej sekcji możesz wprowadzić informacje o kontakcie, takie jak nazwa, adres, adres e-mail i tak dalej. Opcje umożliwiają sterowanie ustawieniami, na przykład tym, jakie informacje są wyświetlane dla każdego kontaktu.

- **Nazwa** Pełna nazwa kontaktu.
- **Alias** Wewnętrzna nazwa elementu. Zwykle można pozostawić to pole puste, a Joomla wypełni je domyślną wartością Tytuł zapisaną małymi literami i z myślnikami zamiast spacji.

### Karta edycji kontaktu

Tutaj wprowadza się podstawowe informacje o kontakcie.

- **Powiązany użytkownik** Jeśli ten kontakt jest powiązany z użytkownikiem, wybierz ikonę *Wybierz użytkownika*, aby wyświetlić wyskakujące okno, w którym można wybrać jednego z zarejestrowanych użytkowników. Powiązanego użytkownika można usunąć za pomocą przycisku *- Brak użytkownika -* w wyskakującym oknie wyboru użytkownika.
- **Obraz** Obraz wyświetlany dla tego kontaktu. Wybierz plik obrazu z listy rozwijanej. Lista zawiera obrazy z folderu „images/stories”. Obrazy można przesyłać za pomocą komponentu Media.
- **Stanowisko:** Aktualne stanowisko kontaktu.
- **E-mail** Adres e-mail kontaktu. Pamiętaj, że adresy e-mail w Joomla! można chronić przed „spambotami” przez włączenie dodatku „Content-Email Cloaking”. Jest on domyślnie włączony.
- **Adres** Ulica i numer kontaktu.
- **Miasto lub dzielnica** Miasto lub dzielnica kontaktu.
- **Województwo lub hrabstwo** Województwo lub hrabstwo kontaktu.
- **Kod pocztowy / ZIP** Kod pocztowy kontaktu.
- **Kraj** Kraj kontaktu.
- **Telefon** Numer telefonu kontaktu.
- **Telefon komórkowy** Numer telefonu komórkowego kontaktu.
- **Faks** Numer faksu kontaktu.
- **Witryna internetowa** Adres witryny internetowej kontaktu.
- **Pola sortowania** Aby włączyć pola sortowania dla list kategorii, przejdź do ekranu **Kontakty → Opcje** i ustaw **Układy list → Sortuj według** na **Nazwę sortowania**. Następnie należy używać rzeczywistych słów do sortowania. Na przykład dla pierwszego kontaktu ustaw **Pierwsze pole sortowania** na **Kowalski**, a drugie pole na **Jan**; dla drugiego kontaktu ustaw **Pierwsze pole sortowania** na **Kowalski**, a drugie pole na **Janina**. Trzecie pole nie jest w tym przypadku używane. Pola sortowania są polami znakowymi, dlatego jeśli chcesz sortować według wieku, dla wieku poniżej 10 lat musisz wprowadzić 0x, na przykład 08.
  - **Pierwsze pole sortowania** Nazwa używana jako pierwsze pole sortowania.
  - **Drugie pole sortowania** Nazwa używana jako drugie pole sortowania.
  - **Trzecie pole sortowania** Nazwa używana jako trzecie pole sortowania.
- **Status**: Status publikacji elementu. Możliwe wartości:
  - *Opublikowany*: Element jest opublikowany. Tylko ten stan umożliwia zwykłym użytkownikom witryny wyświetlanie tego elementu.
  - *Nieopublikowany*: Element nie jest opublikowany.
  - *Zarchiwizowany*: Element został zarchiwizowany.
  - *Wyrzucony*: Element został przeniesiony do kosza.
- **Kategoria** Kategoria, do której należy ten element.
- **Wyróżniony** Określa, czy element będzie wyświetlany w widoku wyróżnionych.
- **Dostęp** Poziom dostępu do wyświetlania tego elementu.
- **Język** Język elementu.
- **Tagi** Wprowadź co najmniej jeden opcjonalny tag dla tego elementu. Istniejące tagi można wybrać, wprowadzając kilka pierwszych liter. Możesz również utworzyć nowe tagi, wprowadzając je tutaj. Tagi umożliwiają wyświetlanie list powiązanych elementów w różnych typach treści (na przykład artykułów, kontaktów i kategorii).
- **Uwaga dotycząca wersji** Opcjonalne pole służące do identyfikowania tej wersji elementu w oknie historii wersji elementu.

### Karta informacji dodatkowych

![Karta edycji kontaktu](../../../pl/images/contacts/contacts-edit/02-miscellaneous-tab.png)

Dodatkowe informacje o tym kontakcie można wprowadzić za pomocą edytora.

### Karta wyświetlania

![Karta edycji kontaktu w Kontaktach](../../../pl/images/contacts/contacts-edit/03-display-tab.png)

- **Pokaż kategorię** Pokaż lub ukryj kategorię kontaktu.
- **Pokaż listę kontaktów** Pokaż lub ukryj listę kontaktów.
- **Format wyświetlania** Określa styl używany do wyświetlania sekcji formularza kontaktu.
- **Tagi** Określa, czy ukryć, czy pokazać tagi tego elementu.
- **Informacje kontaktowe** Pokaż lub ukryj informacje kontaktowe.
- **Informacje różne** Pokaż lub ukryj informacje różne.
- **vCard** Pokaż lub ukryj łącze vCard dla tego kontaktu.
- **Pokaż artykuły użytkownika** Jeśli ten kontakt jest powiązany z użytkownikiem i wybrano ustawienie Pokaż, zostanie wyświetlona lista artykułów utworzonych przez tego użytkownika.
- **Liczba artykułów do wyświetlenia** Liczba artykułów do wyświetlenia.
- **Profil użytkownika** Jeśli ten kontakt jest powiązany z użytkownikiem i wybrano ustawienie Pokaż, zostanie wyświetlony profil tego użytkownika.
- **Pokaż grupy niestandardowych pól użytkownika** Pokaż niestandardowe pola użytkownika należące do wszystkich lub tylko wybranych grup pól.
- **Łącza kontaktu** Pokaż lub ukryj łącza kontaktu.
- **Etykieta łącza A** Etykieta dodatkowego łącza dla tego kontaktu.
- **Adres URL łącza A** Adres URL dodatkowego łącza dla tego kontaktu.
- **Etykieta łącza B** Etykieta dodatkowego łącza dla tego kontaktu.
- **Adres URL łącza B** Adres URL dodatkowego łącza dla tego kontaktu.
- **Etykieta łącza C** Etykieta dodatkowego łącza dla tego kontaktu.
- **Adres URL łącza C** Adres URL dodatkowego łącza dla tego kontaktu.
- **Etykieta łącza D** Etykieta dodatkowego łącza dla tego kontaktu.
- **Adres URL łącza D** Adres URL dodatkowego łącza dla tego kontaktu.
- **Etykieta łącza E** Etykieta dodatkowego łącza dla tego kontaktu.
- **Adres URL łącza E** Adres URL dodatkowego łącza dla tego kontaktu.
- **Układ** Użyj innego układu niż widok dostarczony z komponentem lub układy zastępujące w szablonach.

### Karta formularza

![Karta edycji kontaktu w Kontaktach](../../../pl/images/contacts/contacts-edit/04-form-tab.png)

- **Formularz kontaktowy** Pokaż lub ukryj formularz e-mail. Jeśli wybrano ustawienie Pokaż, wyświetlany jest formularz umożliwiający użytkownikowi wysłanie wiadomości e-mail do kontaktu z witryny internetowej.
- **Wyślij kopię do nadawcy** Pokaż lub ukryj pole wyboru:
  *Wyślij kopię tej wiadomości na własny adres e-mail.*
- **Sprawdzanie sesji** Sprawdź istnienie pliku cookie sesji. Oznacza to, że użytkownicy, którzy mają wyłączoną obsługę plików cookie, nie będą mogli wysyłać wiadomości e-mail.
- **Niestandardowa odpowiedź** Wyłącza automatyczną odpowiedź, umożliwiając wtyczkom obsługę integracji z innymi systemami.
- **Przekierowanie kontaktu** Wprowadź alternatywny adres URL, na który użytkownik zostanie przekierowany po wysłaniu wiadomości.

*Przetłumaczone przez openai.com*