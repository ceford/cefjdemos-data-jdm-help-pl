<!--
{
    "source": "https://docs.joomla.org/Help4.x:Fields:_Edit",
    "title": "Komponent: Edycja pola",
    "description": " ",
    "author": ""
}
-->

## Opis

Strona *Komponent: Edycja pola* wygląda podobnie dla wszystkich komponentów,
które implementują pola, ale tytuł strony zmienia się w zależności od kontekstu:
*Artykuły: Edycja pola*, *Kontakty: Edycja pola* lub *Użytkownicy: Edycja pola*.

Karta **Ogólne** zmienia się w zależności od typu edytowanego pola, a po
zapisaniu pola nie można już zmienić jego typu. Jednak usuwanie pól i tworzenie
nowych jest łatwe.

### Wspólne elementy

Niektóre aspekty tej strony zostały opisane w osobnych artykułach pomocy:

* [Paski narzędzi](jdocmanual?article=help/common-elements/toolbars).
* [Karta publikowania](jdocmanual?article=help/common-elements/edit-publishing).
* [Karta uprawnień](jdocmanual?article=help/common-elements/edit-permissions).

## Jak uzyskać dostęp

* Wybierz **Treść → Pola** z menu administratora. Lub...
* Wybierz **Kontakty → Pola** z menu administratora. Lub...
* Wybierz **Użytkownicy → Pola** z menu administratora. Następnie...
  * Wybierz przycisk **Nowy** na pasku narzędzi, aby utworzyć nowe pole. Lub...
  * Wybierz **Tytuł** z listy, aby edytować istniejące pole.

**Uwaga:** Istnieje lista rozwijana umożliwiająca tworzenie pól dla kategorii
oraz wiadomości e-mail w komponencie Kontakt. Przygotowanie odpowiednich
nadpisań szablonu wymaga pewnego doświadczenia w programowaniu.

## Zrzut ekranu

![Edycja pola artykułów](../../../pl/images/fields/fields-edit/01-articles-edit-field.png)

## Pola formularza

- **Tytuł** Tytuł tego pola.

### Karta Ogólne

#### Lewy panel

Parametry wszystkich pól:

- **Typ** Podczas tworzenia pola można wybrać jeden z 16 typów pól. Po
  zapisaniu pola ten typ jest stały.
- **Nazwa** Nazwa będzie używana do identyfikowania pola. Pozostaw to pole
  puste, a Joomla wypełni je domyślną wartością na podstawie tytułu.
- **Etykieta** Użyj opisowego tekstu pola jako jego etykiety. Ten tekst nie
  jest tłumaczony. Jeśli nie wprowadzisz tekstu etykiety, tekst tytułu
  zostanie również użyty jako tekst etykiety.
- **Opis** Opis pola. Tekst, który będzie wyświetlany jako etykieta narzędzia,
  gdy użytkownik umieści kursor myszy nad polem tekstowym podczas korzystania
  z niego na zapleczu przy tworzeniu artykułu lub kontaktu albo w komponencie
  innej firmy obsługującym pola. Ten tekst nie jest tłumaczony. Opis ten nie
  jest widoczny w witrynie.
- **Wymagane** Czy jest to pole obowiązkowe? W takim przypadku pole musi zostać
  wypełnione przed przesłaniem artykułu lub kontaktu albo w komponencie innej
  firmy obsługującym pola.

#### Prawy panel

- **Stan** Stan publikacji tego pola.
  - *Opublikowane* Pole jest widoczne podczas edycji artykułu lub kontaktu.
    Jest również widoczne w witrynie.
  - *Nieopublikowane* Pole nie będzie widoczne dla użytkowników podczas edycji
    artykułu lub kontaktu.
  - *Zarchiwizowane* Pole nie będzie już wyświetlane podczas edycji artykułu
    lub kontaktu. Można je otworzyć w sekcji Pól po ustawieniu filtra na
    zarchiwizowane.
  - *Przeniesione do kosza* Pole zostało usunięte, ale nadal znajduje się w
    bazie danych. Można je trwale usunąć z bazy danych w sekcji Pól za pomocą
    funkcji Opróżnij kosz.
- **Grupa pól** Możesz przypisać pole do grupy pól.
- **Kategoria** Możesz przypisać pole do jednej lub większej liczby kategorii.
  Pamiętaj, że domyślna opcja *Wszystkie* nie obejmuje artykułów
  *Nieprzypisane*.
- **Dostęp** Wybierz poziom dostępu do wyświetlania tego pola. Poziomy dostępu
  zależą od ustawień w sekcji *Użytkownicy: Poziomy dostępu*.
- **Język** Wybierz język tego pola. Jeśli nie korzystasz z funkcji
  wielojęzyczności Joomla, pozostaw domyślną opcję *Wszystkie*.
- **Notatka** Opcjonalne pole na osobiste notatki dotyczące tego pola.

### Karta Opcje

![Karta opcji edycji pola artykułów](../../../pl/images/fields/fields-edit/02-options-tab.png)

#### Opcje formularza

- **Symbol zastępczy** Tekst zastępczy, który pojawi się wewnątrz pola
  jako podpowiedź dotycząca wprowadzanej wartości. Symbol zastępczy jest aktywny w zapleczu
  podczas tworzenia artykułu, kontaktu lub komponentu innej firmy,
  który obsługuje pola. Nie jest widoczny w witrynie.
- **Klasa pola** Atrybuty klasy pola podczas jego
  renderowania. Jeśli potrzebne są różne klasy, należy je wymienić,
  oddzielając spacjami.
- **Klasa etykiety (formularz)** Klasa CSS stosowana do etykiety pola, gdy
  pole jest w trybie edycji (wprowadzanie danych do pola).
- **Edytowalne w** W której części witryny powinno być wyświetlane pole.
  W zapleczu, w witrynie czy w obu miejscach?
- **Atrybut Showon** Warunkowo wyświetla lub ukrywa pole w zależności
  od wartości innych pól. Używana składnia, na przykład:
  `list-of-items:value1[OR]list-of-items:value2`
  - list-of-items: *nazwa* utworzonego wcześniej pola, od
    którego wyświetlanie tego pola będzie zależne.
  - value1: Wartość wymagana, aby zależne od niej pole zostało
    wyświetlone.
  - `[OR]`: Służy do utworzenia wyboru spośród wielu pól. W tym przykładzie
    pole zostanie wyświetlone, gdy pole *list-of-items* będzie miało wartość:
    *value1* LUB *value2*
  - `[AND]`: Służy do połączenia wielu pól. To pole zostanie wyświetlone tylko
    wtedy, gdy pole *list-of-items* będzie miało wartość: *value1* ORAZ *value2*
  - Można również użyć wartości *nie równa się*, jak w przykładzie
    *list-of-items!:value1*. Składnia spowoduje wyświetlenie tego pola tylko wtedy,
    gdy *list-of-items* nie będzie równe *value1*
  - Aby wyświetlić to pole, gdy pole *list-of-items* zostało wybrane i
    nie ma pustej wartości, należy użyć składni *list-of-items!:* (bez
    określania wartości).

**Uwaga:** Pola podformularza inaczej obsługują identyfikator *name* pola *list-of-items*.
Jeśli utworzysz niestandardowe pole podformularza i dodasz tam to pole
warunkowe, musisz użyć *field\[ID\]*
zamiast *list-of-items*, gdzie ID to identyfikator pola
*list-of-items*. Dlatego atrybut *showon* dla tworzonego pola warunkowego
musi mieć postać: `field36:value1[OR]field36:value2`, gdzie
36 jest identyfikatorem pola „Lista elementów”.

#### Opcje wyświetlania

- **Klasa wyświetlania** Klasa kontenera pola w wynikach.
- **Klasa wartości** Klasa wartości pola w wynikach.
- **Etykieta** Wyświetla etykietę podczas renderowania pola.
- **Klasa etykiety (wynik)** Klasa CSS stosowana do etykiety pola, gdy
  jest wyświetlana (podczas wyświetlania wyniku pola).
- **Automatyczne wyświetlanie** Joomla oferuje zdarzenia treści, które są
  wywoływane podczas procesu tworzenia treści. W tym miejscu można
  określić, jak pola powinny być zintegrowane z treścią. Możesz wybrać
  - Po tytule
  - Przed wyświetleniem treści
  - Po wyświetleniu treści
  - Nie wyświetlaj automatycznie
- **Prefiks** Stały tekst wyświetlany przed polem, na przykład &pound;.
- **Sufiks** Stały tekst wyświetlany za polem, na przykład &euro;.
- **Układ** Jeśli istnieje niestandardowy układ, zostanie on wybrany w tym miejscu.
- **Wyświetlanie w trybie tylko do odczytu** Jeśli pole jest tylko do odczytu (na przykład
  użytkownik nie ma odpowiedniego poziomu dostępu), czy pole powinno być wyświetlane,
  czy ukryte?

#### Inteligentne wyszukiwanie

- **Indeks wyszukiwania**  Ostrzeżenie: Gdy wybrana jest opcja *Uczyń dostępnym do wyszukiwania*, treść
  pola jest indeksowana z uprawnieniami do wyświetlania elementu treści.
  Może to prowadzić do niezamierzonego ujawnienia informacji.

*Przetłumaczone przez openai.com*