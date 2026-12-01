<!--
{
    "source": "https://docs.joomla.org/Help4.x:Templates:_Edit_Style",
    "title": "Szablony: edytuj styl",
    "description": " ",
    "author": ""
}
-->

## Opis

Strona *Szablony: edytuj styl* służy do edytowania stylów szablonów. Podczas 
pierwszej instalacji szablonu tworzony jest dla niego domyślny styl. Domyślny 
styl szablonu będzie miał taką samą nazwę jak szablon z przyrostkiem 
*- Default*. Aby utworzyć inną odmianę domyślnego stylu szablonu, zaznacz 
pole wyboru domyślnego stylu i kliknij ikonę *Duplikuj* na pasku narzędzi. Następnie edytuj duplikat.

### Wspólne elementy

Niektóre elementy tej strony zostały opisane w osobnych artykułach Pomocy:

* [Paski narzędzi](jdocmanual?article=help/common-elements/toolbars).

## Jak uzyskać dostęp

- Wybierz **System → Panel szablonów → Style szablonów witryny**
  z menu administratora. Lub...
- Wybierz **System → Panel szablonów → Style szablonów administratora**
  z menu administratora. Następnie...
  - W kolumnie Styl wybierz nazwę stylu szablonu, który chcesz edytować.

## Zrzut ekranu

![edytor zakładki edycji stylu szablonu Cassiopeia](../../../pl/images/templates/templates-edit-style/01-details-tab.png)

## Pola formularza

- **Nazwa stylu** Nazwa stylu. Jest to nazwa wyświetlana
  w kolumnie Styl na ekranie *Szablon: style*.

### Karta Szczegóły

- **Informacje** Nazwa szablonu, oznaczenie Witryna lub Administrator
  oraz krótki opis.

### Karta Zaawansowane

![edytor zakładki edycji stylu szablonu Cassiopeia](../../../pl/images/templates/templates-edit-style/02-advanced-tab.png)

Ta sekcja może nie być dostępna dla wszystkich stylów. Jeśli szablon, z którego
wywodzi się styl, ma konfigurowalne opcje, będą one dostępne
tutaj. To właśnie te dodatkowe opcje konfiguracyjne umożliwiają
posiadanie wielu różnych stylów szablonów z odmiennymi wariantami tych
opcji. Dostępne opcje będą się różnić w zależności od opcji udostępnionych
przez twórcę szablonu.

### Ustawienia kolorów Atum

Domyślny szablon administratora umożliwia eksperymentowanie z wariantami kolorów. Zapisz i sprawdź!

### Ustawienia obrazów Atum

Możesz wybrać obraz zastępujący **Logo logowania** w
formularzu logowania administratora oraz **Logo marki** na pasku tytułu administratora
w trybie rozwiniętym i kompaktowym. Domyślnie używane są logotypy marki Joomla. Na pasku tytułu słowo Joomla! jest obecne w wersji
**Duża marka**, a pominięte w wersji **Mała marka**.
Wybierz **Przełącz menu**, aby zobaczyć zmianę.

Jeśli podasz własną małą markę, musisz również podać nadpisanie stylu szerokości. Aby to zrobić, utwórz plik user.css w katalogu głównym szablonu
i wstaw poniższy kod, zastępując jednak 3rem odpowiednią szerokością dla
swojego obrazu:

       .header .logo.small {
           width: 3rem;
       }

### Karta Przypisanie menu

![edytor zakładki edycji stylu szablonu Cassiopeia](../../../pl/images/templates/templates-edit-style/03-menu-assignment-tab.png)

Ta sekcja zawiera wszystkie pozycje menu skonfigurowane w Twojej witrynie
Joomla!. Aby zastosować bieżący styl do odpowiadającej pozycji menu strony
internetowej, zaznacz pole wyboru obok pozycji menu. Możesz kliknąć przycisk *Przełącz
zaznaczenie*, aby odwrócić wybór pozycji menu.

**Uwaga** Jeśli pole wyboru jest wyszarzone i nie można go zaznaczyć, może to
oznaczać, że pozycja menu jest używana przez innego użytkownika. Możesz sprawdzić,
czy tak jest, przechodząc do ekranu menedżera menu odpowiedniego menu.
Jeśli obok pozycji menu znajduje się symbol kłódki, oznacza to, że jest ona obecnie
używana przez innego użytkownika.

*Tłumaczenie wykonane przez openai.com*