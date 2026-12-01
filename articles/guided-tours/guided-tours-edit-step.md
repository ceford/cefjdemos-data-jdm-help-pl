<!--
{
    "source": "https://docs.joomla.org/Help4.x:Guided_Tours:_New_or_Edit_Step",
    "title": "Wycieczki z przewodnikiem: edycja kroku",
    "description": " ",
    "author": ""
}
-->

## Opis

Ta strona służy do dodawania nowego kroku lub edytowania istniejącego kroku wycieczki.

### Wspólne elementy

Niektóre aspekty tej strony zostały omówione w osobnych artykułach pomocy:

* [Paski narzędzi](jdocmanual?article=help/common-elements/toolbars).
* [Karta publikowania](jdocmanual?article=help/common-elements/edit-publishing).

## Jak uzyskać dostęp

- Wybierz **System -> Zarządzaj -> Wycieczki z przewodnikiem** z menu administratora.
- Wybierz przycisk z numerem **Kroków** dla wycieczki, aby otworzyć stronę kroków wycieczki.
- Wybierz przycisk paska narzędzi **Nowy**, aby dodać krok.
- Wybierz **Tytuł** z listy, aby edytować krok.

## Zrzut ekranu

![Edycja kroku wycieczki z przewodnikiem](../../../pl/images/guided-tours/guided-tours-edit-step/01-edit-step-tab.png)

## Pola formularza

- **Tytuł** Tytuł tego kroku. Zwykle jest to wezwanie do działania, na przykład `Wprowadź tytuł`, jeśli krok wymaga interakcji użytkownika. Jeśli tytuł jest kluczem językowym, wyświetlane jest dodatkowe pole przedstawiające tłumaczenie tego klucza dla języka użytkownika.

### Karta edycji kroku

#### Lewy panel

- **Opis** W tym miejscu wprowadza się opis kroku, zwykle szczegółowe wyjaśnienie lub pomoc dotyczącą kroku.
  Opis kroku może być kluczem językowym. W takim przypadku dodatkowe pole zawiera przetłumaczony opis tego klucza dla języka użytkownika.

#### Prawy panel

- **Pozycja** Pozycja kroku względem informacji, do której się odnosi.
  - **Dół** Krok jest wyświetlany poniżej elementu docelowego.
  - **Środek** Krok jest wyświetlany na środku ekranu. Jeśli brakuje elementu docelowego, jest to pozycja domyślna.
  - **Lewa** Krok jest wyświetlany po lewej stronie elementu docelowego.
  - **Prawa** Krok jest wyświetlany po prawej stronie elementu docelowego.
  - **Góra** Krok jest wyświetlany nad elementem docelowym.
- **Element docelowy** Element ekranu, do którego odnosi się krok. Używa składni CSS.

  Na przykład *.button-new* wskaże przycisk strony mający klasę
  *button-new*.

  Jeśli element docelowy nie jest unikatowy, używany jest pierwszy znaleziony element docelowy. Podczas tworzenia kroków interaktywnych upewnij się, że element docelowy może otrzymać fokus, aby zapewnić dostępność. Można użyć kilku selektorów oddzielonych przecinkami. Pierwszy prawidłowy selektor stanie się elementem docelowym (selektor jest prawidłowy, jeśli: został znaleziony na stronie, nie jest wyłączony, tylko do odczytu ani ukryty). Jeśli element docelowy został ustawiony, ale nie został znaleziony lub jest nieprawidłowy, wycieczka nie zostanie przerwana, lecz krok zostanie wyświetlony na środku ekranu.
- **Typ** Typ kroku.
  - **Dalej** Użytkownik przechodzący wycieczkę przejdzie do następnego kroku.
  - **Przekierowanie** Krok przekieruje do innej strony.
  - **Interaktywny** Krok wymaga interakcji użytkownika, takiej jak wprowadzenie danych.
- **Adres URL** Adres URL, do którego należy przekierować w przypadku kroku typu *Przekierowanie*.
  Na przykład *administrator/index.php?option=com_users&view=user&layout=edit*
  przekieruje krok do ekranu edycji użytkownika.
- **Typ interakcji** Typ interakcji dla kroku interaktywnego.
  - **Przesłanie formularza** Element docelowy to przycisk przesyłający formularz.
  - **Pole tekstowe** Element docelowy to tekstowe pole wprowadzania. Jeśli pole jest wymagane, osoba przechodząca wycieczkę nie będzie mogła przejść do następnego kroku, dopóki nie zostaną wprowadzone dane.
  - **Przycisk** Element docelowy to przycisk na ekranie.
  - **Inny** Element docelowy to dowolny inny element formularza.

### Karta opcji

![Karta opcji edycji kroku wycieczki z przewodnikiem](../../../pl/images/guided-tours/guided-tours-edit-step/02-options-tab.png)

## Wskazówki

- Używaj **GUIDEDTOUR** w kluczach językowych jako konwencji wszędzie tam, gdzie używane są klucze językowe (dla tytułu i opisu).

*Przetłumaczone przez openai.com*