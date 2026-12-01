<!--
{
    "source": "https://docs.joomla.org/Help4.x:Menu_Item:_Components_Menu_Container",
    "title": "Pozycja menu: Kontener menu komponent\u00f3w",
    "description": " ",
    "author": ""
}
-->

## Opis

Kontener menu komponentów służy do wyświetlania kontenera komponentów
w interfejsie administratora. Przypadek użycia może wyglądać następująco:

Załóżmy, że chcesz wyświetlać określonym użytkownikom tylko odnośniki
do podzbioru komponentów w swojej witrynie. Superużytkownicy będą
oczywiście widzieć odnośniki do wszystkiego. Możesz to zrobić w
następujący sposób:

- Utwórz nową grupę użytkowników o nazwie, na przykład, Branch, z grupą Public jako nadrzędną.
- Ustaw globalne uprawnienia dla tej grupy na Zezwalaj na logowanie do panelu administratora.
- Utwórz nowe menu o nazwie, na przykład, Branch Menu, bez importowanych ustawień wstępnych.
- Utwórz połączony moduł o nazwie, na przykład, Branch Menu, z menu do wyświetlenia ustawionym na Branch Menu. Ustaw Sprawdzaj menu na Nie, a Dostęp na Public.
- Utwórz pozycję menu Kontener menu komponentów dla menu Branch Menu o nazwie, na przykład, Branch Components.
  - Ukryj wszystkie komponenty, których nie chcesz udostępniać użytkownikom Branch.
  - Pokaż te, do których powinni mieć dostęp.
- Ustaw uprawnienia komponentów dla grupy Branch na dozwolone dla wszystkich opcji z wyjątkiem Konfiguruj ACL i Konfiguruj opcje.

Dla superużytkownika menu administratora będzie zawierać oczywiste
powielenie odnośników. Użytkownik Branch zobaczy jednak tylko menu
Branch Components i pulpit główny. Konieczne będzie również dostosowanie
uprawnień Dostęp do modułów ikon skrótów znajdujących się w tym miejscu!
Naprawdę trzeba też utworzyć moduł pulpitu dla każdego komponentu, do
którego użytkownicy Branch mają dostęp.

W przypadku użytkowników, którzy potrzebują dostępu do artykułów, możesz
dodać więcej pozycji menu do menu Branch Menu. W ten sposób możesz
zbudować kompletne niestandardowe menu dla użytkowników Branch.

### Elementy wspólne

Niektóre aspekty tej strony omówiono w osobnych artykułach pomocy:

* [Paski narzędzi](jdocmanual?article=help/common-elements/toolbars).
* [Karta Typ odnośnika](jdocmanual?article=help/menu-items-common/menu-item-link-type).

## Jak uzyskać dostęp

Aby utworzyć nową pozycję menu kontenera komponentów:

- Utwórz nowe menu, wybierając **Menu → Zarządzaj** w menu administratora.
  - Wybierz **Administrator** z listy rozwijanej *Witryna/Administrator*.
  - Wybierz przycisk **Nowy** na pasku narzędzi. Wypełnij formularz:
    - **Tytuł** Branch Menu
    - **Unikalna nazwa** branch_menu
    - **Opis** Niestandardowe menu dla Branch.
    - **Importuj ustawienia wstępne** Brak
    - **Zapisz**
    - **Uprawnienia** Wybierz grupę *Branch* i ustaw wszystkie opcje na *Zezwalaj*.
    - **Zapisz i zamknij**
    - Wybierz przycisk **Utwórz moduł** i wypełnij formularz dialogowy:
    - **Tytuł** Branch Components
    - **Sprawdzaj menu** Nie (w przeciwnym razie pojawi się komunikat zachęcający do *włączenia trybu odzyskiwania menu*).
    - **Dostęp** Specjalny
    - **Pozycja** Menu
- Wybierz **Menu → \[nazwa menu\]** w menu administratora.
- Wybierz przycisk **Nowy** na pasku narzędzi, aby utworzyć nową pozycję menu.
- Wybierz przycisk **Wybierz** dla typu pozycji menu.
- Wybierz odnośnik **Lista kontenera komponentów** w sekcji
  **Odnośniki systemowe** w modalnym oknie dialogowym Typ pozycji menu.

Aby edytować istniejącą pozycję menu kontenera komponentów, wybierz jej
tytuł na liście pozycji menu.

## Zrzut ekranu

![Pozycja menu Kontener menu komponentów](../../../../en/images/menu-items/administrator/components-menu-container/01-details-tab.png)

## Pola formularza

- **Nazwa** Nazwa pozycji menu, na przykład *Branch Menu*. Pojawi się
  na dole menu administratora.
- **Alias** Wewnętrzna nazwa pozycji. Zwykle można pozostawić to pole
  puste, a Joomla wypełni je domyślną wartością na podstawie tytułu,
  zapisaną małymi literami i z myślnikami zamiast spacji.

### Karta Szczegóły

#### Lewy panel

- **Typ pozycji menu** W tym przypadku *Kontener menu komponentów*.
- **Pokaż lub ukryj pozycje menu** Lista pozycji menu z przyciskami do
  ustawiania ich widoczności. Jeśli dla pozycji nadrzędnej ustawiono
  *Ukryj*, wszystkie pozycje podrzędne również zostaną ukryte, nawet jeśli
  ustawiono dla nich *Pokaż*.

#### Prawy panel

- **Menu** Pokazuje, w którym menu pojawi się odnośnik.
- **Nadrzędna** Pozycja (kategoria, pozycja menu itd.), która jest
  nadrzędna dla edytowanej pozycji.
- **Kolejność** Wskazuje kolejność tej pozycji menu w menu. Domyślnie
  pozycja menu jest dodawana na końcu menu. Ta pozycja menu zostanie
  przeniesiona na pozycję bezpośrednio po pozycji menu wybranej z listy
  rozwijanej. Należy pamiętać, że kolejność pozycji menu można również
  zmienić w Menedżerze pozycji menu.
- **Status** Status publikacji pozycji.
- **Notatka** Jest to zazwyczaj pole przeznaczone do użytku administratora
  witryny (na przykład do udokumentowania informacji o tej pozycji) i nie
  jest wyświetlane w części frontowej witryny.

## Wskazówki

- Pozycja **Branch Components** pojawia się na dole menu administratora.
  Dostęp do głównego menu administratora i do tej sekcji można dostosować
  dla grupy Branch.

*Przetłumaczone przez openai.com*