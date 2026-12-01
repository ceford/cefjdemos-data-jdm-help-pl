<!--
{
    "source": "https://docs.joomla.org/Help5.x:Field_Groups:_Edit",
    "title": "Komponent: Edytowanie grupy p\u00f3l",
    "description": " ",
    "author": ""
}
-->

## Opis

Grupy pól służą do zbierania powiązanych pól na nazwanej karcie w
formularzu wprowadzania danych. Komponent: Edytowanie grupy pól jest podobny
dla wszystkich komponentów implementujących pola, ale tytuł strony zmienia się
w zależności od kontekstu:
Artykuły: Edytowanie grupy pól, Kontakty: Edytowanie grupy pól lub Użytkownicy: Edytowanie grupy
pól.

### Wspólne elementy

Niektóre aspekty tej strony zostały omówione w osobnych artykułach pomocy:

* [Paski narzędzi](jdocmanual?article=help/common-elements/toolbars).
* [Karta publikowania](jdocmanual?article=help/common-elements/edit-publishing).
* [Karta uprawnień](jdocmanual?article=help/common-elements/edit-permissions).

## Jak uzyskać dostęp

* Wybierz **Treść → Grupy pól** z menu administratora. Lub...
* Wybierz **Kontakty → Grupy pól** z menu administratora. Lub...
* Wybierz **Użytkownicy → Grupy pól** z menu administratora. Następnie...
  * wybierz przycisk **Nowy** na pasku narzędzi, aby utworzyć nowe pole. Lub...
  * Wybierz **Tytuł** z listy, aby edytować istniejące pole.

**Uwaga:** Dostępna jest lista rozwijana umożliwiająca tworzenie pól dla
kategorii i wiadomości e-mail w komponencie Kontakt. Przygotowanie odpowiednich
nadpisań szablonu wymaga pewnego doświadczenia w programowaniu.

## Zrzut ekranu

Ten przykład przedstawia stronę *Artykuły: Edytowanie grupy pól*. Strony *Kontakty: Edytowanie grupy pól*
i *Użytkownicy: Edytowanie grupy pól* wyglądają podobnie.

![edytowanie grupy pól artykułów](../../../pl/images/fields/field-groups-edit/01-edit-field-group.png)

## Pola formularza

- **Tytuł** Tytuł tej grupy pól.

### Ogólne

#### Lewy panel

- **Opis** Tekst, który będzie wyświetlany jako podpowiedź po najechaniu
  kursorem na pole tekstowe podczas tworzenia artykułu, kontaktu lub
  elementu komponentu innej firmy obsługującego pola niestandardowe. Ten tekst
  nie jest tłumaczony. Ten opis nie jest widoczny w interfejsie użytkownika.

#### Prawy panel

- **Stan** Stan publikacji tej grupy pól.
  - *Opublikowana* Grupa pól jest widoczna podczas edytowania artykułu lub
    kontaktu. Jest również widoczna w interfejsie użytkownika.
  - *Nieopublikowana* Grupa pól nie będzie widoczna dla użytkowników podczas
    edytowania artykułu lub kontaktu.
  - *Zarchiwizowana* Grupa pól nie będzie już wyświetlana podczas edytowania artykułu
    lub kontaktu. Można ją otworzyć w sekcji Grupy pól po ustawieniu filtra na
    zarchiwizowane.
  - *Przeniesiona do kosza* Grupa pól jest usunięta, ale nadal znajduje się w bazie danych. Można ją
    trwale usunąć z bazy danych w sekcji Grupy pól za pomocą funkcji
    Opróżnij kosz.
- **Dostęp** Wybierz poziom dostępu do wyświetlania tej grupy pól. Poziomy
  dostępu zależą od ustawień w sekcji Użytkownicy: Poziomy dostępu.
- **Język** Wybierz język tej grupy pól. Jeśli nie korzystasz z funkcji
  wielojęzyczności Joomla, pozostaw domyślną wartość *Wszystkie*.
- **Notatka** Opcjonalne pole umożliwiające dodanie własnych notatek dotyczących grupy pól.

### Opcje

- **Wyświetlaj w trybie tylko do odczytu** Jeśli grupa pól jest tylko do odczytu (być może
  użytkownik nie ma odpowiedniego poziomu dostępu), określ, czy grupa pól ma być
  wyświetlana, czy ukryta.

*Przetłumaczone przez openai.com*