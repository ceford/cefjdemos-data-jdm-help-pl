<!--
{
    "source": "https://docs.joomla.org/Help4.x:Guided_Tours:_New_or_Edit_Tour",
    "title": "Wycieczki z przewodnikiem: edytowanie wycieczki",
    "description": " ",
    "author": ""
}
-->

## Opis

Ta strona służy do dodawania nowej wycieczki lub edytowania istniejącej wycieczki. Wycieczka musi zawierać co najmniej jeden krok. Po utworzeniu wycieczki przejdź do listy wycieczek i wybierz przycisk z etykietą *0* w kolumnie Kroki. Pierwszy krok wycieczki jest tworzony automatycznie na podstawie tytułu i opisu wycieczki.

### Wspólne elementy

Niektóre elementy tej strony zostały opisane w osobnych artykułach pomocy:

* [Paski narzędzi](jdocmanual?article=help/common-elements/toolbars).
* [Karta publikowania](jdocmanual?article=help/common-elements/edit-publishing).

## Jak uzyskać dostęp

- Z menu administratora wybierz **System -> Zarządzanie -> Wycieczki z przewodnikiem**.
- Wybierz przycisk paska narzędzi **Nowa**, aby dodać wycieczkę.
- Wybierz **Tytuł** z listy, aby edytować wycieczkę.

## Zrzut ekranu

![Edycja wycieczki z przewodnikiem](../../../pl/images/guided-tours/guided-tours-edit-tour/01-edit-tour-tab.png)

## Pola formularza

- **Tytuł** Tytuł wycieczki. Jeśli tytuł jest kluczem językowym, wyświetlane jest dodatkowe pole zawierające tłumaczenie tego klucza dla ustawień regionalnych użytkownika.
- **Identyfikator wycieczki** Unikalny identyfikator wycieczki. Podczas wybierania opcji *Zapisz* lub *Zapisz jako kopię* domyślnie podawana jest wartość. Zalecany format to *nazwiskoautora-nazwawycieczki*, *nazwafirmy-nazwawycieczki* lub *domena-nazwawycieczki*. Ten identyfikator ma kilka zastosowań: umożliwia rozpoczęcie wycieczki z dowolnego miejsca (nie tylko z modułu Wycieczki z przewodnikiem), rozróżnianie wycieczek pochodzących z różnych źródeł, a w witrynach wielojęzycznych określa strukturę nazw plików językowych.

### Karta Edytowanie wycieczki

#### Lewy panel

- **Względny adres URL** Względna ścieżka, od której wycieczka ma się rozpocząć. Aby na przykład rozpocząć wycieczkę ze strony wycieczek, wpisz `administrator/index.php?option=com_guidedtours&view=tours`.
- **Opis** W tym miejscu wpisujesz opis wycieczki. Opis wycieczki może być kluczem językowym. W takim przypadku dodatkowe pole zawiera przetłumaczony opis tego klucza dla ustawień regionalnych użytkownika.

#### Prawy panel

- **Wybór komponentu** Wycieczka będzie wyświetlana w pierwszej kolejności na stronach wybranych rozszerzeń. Użyj opcji *Wszystkie*, aby wyświetlać wycieczkę na wszystkich stronach. Po ustawieniu opcji *Wszystkie* wycieczka jest umieszczana na końcu listy wycieczek kontekstowych w rozwijanym menu modułu. To pole jest wymagane.
- **Automatyczne uruchamianie** Umożliwia automatyczne uruchomienie wycieczki, gdy użytkownik znajdzie się w kontekście, w którym wycieczka powinna być wyświetlana.

## Wskazówki

- Istnieją 2 metody wstawiania obrazu do opisu wycieczki za pomocą edytora TinyMCE.
  1. Lista rozwijana **Treść CMS** zapewnia dostęp do ekranu **Media**, który umożliwia przeglądanie plików obrazów i przesyłanie obrazów.
  2. Lista rozwijana *Wstaw* zawiera prosty formularz, w którym należy podać adres URL obrazu. Służy do wstawiania obrazów zewnętrznych.
- Wycieczki można tworzyć dla środowisk wielojęzycznych na 2 sposoby:
  1. Utworzyć jedną wycieczkę dla każdego obsługiwanego języka.
  2. Utworzyć tylko jedną wycieczkę dla wszystkich języków i używać kluczy językowych w tytule i opisie.
- Używaj **GUIDEDTOUR** w kluczach językowych jako konwencji wszędzie tam, gdzie są używane klucze językowe (w tytule i opisie).

*Przetłumaczone przez openai.com*