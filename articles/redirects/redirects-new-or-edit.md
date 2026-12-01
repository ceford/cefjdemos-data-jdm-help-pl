<!--
{
    "source": "https://docs.joomla.org/Help4.x:Redirects:_New_or_Edit",
    "title": "Przekierowania: nowe lub edytuj",
    "description": " ",
    "author": ""
}
-->

## Opis

Strona *Przekierowania: nowe lub edytuj* służy do dodawania nowego przekierowania lub edytowania istniejącego. Adres URL, z którego chcesz przekierować, nie może być działającym adresem w Twojej witrynie, który faktycznie ładuje stronę internetową. Może to być adres URL strony internetowej, którą wyłączyłeś w interfejsie administratora Joomla!. Podany podczas tworzenia przekierowania źródłowy adres URL powinien być pełnym adresem URL, takim jak wpisywany w przeglądarce internetowej. Podany podczas tworzenia przekierowania docelowy adres URL również musi być pełnym adresem URL.

### Wspólne elementy

Niektóre elementy tej strony zostały omówione w osobnych artykułach pomocy:

* [Paski narzędzi](jdocmanual?article=help/common-elements/toolbars).

## Jak uzyskać dostęp

- Wybierz **System → Przekierowania** z menu administratora. Następnie...
  - Aby utworzyć nowe przekierowanie, kliknij przycisk **Nowe** na pasku narzędzi. Lub...
  - Aby edytować istniejące przekierowanie, kliknij jego odnośnik w kolumnie
    **Wygasły adres URL**.

## Zrzut ekranu

![Odnośniki przekierowań](../../../pl/images/redirects/redirects-new-or-edit/01-redirects-edit.png)

## Pola formularza

### Karta Edytuj/Nowe 1

- **Wygasły adres URL** Adres URL, który ma zostać przekierowany.
- **Nowy adres URL** Adres URL, do którego należy przekierować.
- **Status** Status publikacji elementu. Możliwe wartości:
  - *Włączone* Element jest włączony. Jest to jedyny stan, który pozwala zwykłym użytkownikom witryny wyświetlać ten element.
  - *Wyłączone* Element jest wyłączony.
  - *Zarchiwizowane* Element został zarchiwizowany.
  - *Wyrzucone do kosza* Element został przeniesiony do kosza.
- **Komentarz** Komentarz widoczny wyłącznie dla administratora. Jest przeznaczony przede wszystkim do użytku administratora.
- **ID** Unikalny numer identyfikacyjny tego elementu, przypisywany automatycznie przez Joomla. Służy do wewnętrznej identyfikacji elementu i nie można go zmienić. Podczas tworzenia nowego elementu to pole wyświetla wartość „0” do momentu zapisania nowego wpisu, gdy zostaje mu przypisany nowy identyfikator ID.
- **Data utworzenia** Data utworzenia elementu (artykułu, kategorii itp.).
- **Data ostatniej aktualizacji** Wyświetla datę ostatniej modyfikacji elementu.

## Jak utworzyć przekierowanie

1.  Najpierw upewnij się, że w opcjach konfiguracji globalnej instalacji Joomla! włączyłeś opcję *Używaj przepisywania adresów URL*. Pamiętaj, że samo włączenie opcji *Używaj przepisywania adresów URL* nie wystarczy. Musisz również zmienić nazwę pliku `htaccess.txt` w katalogu serwera WWW, w którym zainstalowano Joomla!, na `.htaccess` lub inną nazwę pliku wymaganą przez serwer WWW Apache dla dodatkowych dyrektyw konfiguracyjnych. W pliku konfiguracyjnym Apache ustawienie to nosi nazwę `AccessFileName`, a domyślnie jest ustawione na `.htaccess`.
2.  Następnie otwórz stronę *Przekierowania: odnośniki* i wybierz przycisk *Nowe* na pasku narzędzi.
3.  Na stronie *Przekierowania: nowe* wprowadź informacje dotyczące przekierowania. Wprowadzając adresy URL w polach *Wygasły adres URL* i *Nowy adres URL*, wpisz pełny adres URL, taki jak wpisywany w przeglądarce internetowej w celu wyświetlenia strony. *Wygasły adres URL* powinien być adresem URL, który nie prowadzi do żadnej prawidłowej strony internetowej w Twojej witrynie. Możesz określić źródłowy adres URL strony Joomla!, którą wyłączyłeś w panelu administratora. Upewnij się, że opcja *Stan* jest ustawiona na **Włączone**.
4.  Wybierz przycisk **Zapisz i zamknij** na pasku narzędzi, aby zapisać nowe przekierowanie i je aktywować.

## Wskazówki

- Wprowadzając adresy URL w polach *Wygasły/źródłowy adres URL* i *Nowy/docelowy adres URL*, wpisz pełny adres URL, taki jak wpisywany w przeglądarce internetowej w celu wyświetlenia strony internetowej.

*Przetłumaczone przez openai.com*