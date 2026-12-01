<!--
{
    "source": "https://docs.joomla.org/Help4.x:Banners:_New_or_Edit_Client",
    "title": "Banery: Edycja klienta",
    "description": " ",
    "author": ""
}
-->

## Opis

Formularz Banery: Edycja klienta służy do wprowadzania lub zmiany danych klienta banera.
Przed utworzeniem banera wymagany jest co najmniej jeden klient banera.

### Typowe elementy

Niektóre elementy tej strony zostały opisane w osobnych
artykułach pomocy:

* [Paski narzędzi](jdocmanual?article=help/common-elements/toolbars).
* [Okno historii wersji](jdocmanual?article=help/common-elements/edit-version-history).

## Jak uzyskać dostęp

- W menu administratora wybierz **Komponenty → Banery → Klienci**.
  - Aby utworzyć nowego klienta, wybierz przycisk **Utwórz** na pasku narzędzi.
  - Aby edytować istniejącego klienta, wybierz jego **nazwę** w kolumnie Klient.

## Zrzut ekranu

![Edycja klienta banera](../../../pl/images/banners/banners-edit-client/01-details-tab.png)

## Pola formularza

- **Nazwa** Nazwa tego klienta.

### Karta Szczegóły

- **Nazwa kontaktu** Nazwa osoby kontaktowej tego klienta.
- **Adres e-mail kontaktu** Adres e-mail klienta banera.
- **Typ zakupu** Typ zakupu banera. Służy do określenia, w jaki sposób klient banera zakupił czas wyświetlania banera — miesięcznie, rocznie itd.
- **Śledź wyświetlenia** Określa, czy śledzić liczbę wyświetleń banera użytkownikom witryny.
- **Śledź kliknięcia** Określa, czy śledzić liczbę kliknięć banera przez użytkowników witryny.
- **Dodatkowe informacje** Wprowadź dodatkowe informacje, które chcesz zapisać dla tego klienta.
- **Status** Status publikacji elementu. Możliwe wartości to:
  - *Opublikowany*: Element jest opublikowany. Jest to jedyny stan, który umożliwia zwykłym użytkownikom witryny wyświetlanie tego elementu.
  - *Nieopublikowany*: Element nie jest opublikowany.
  - *Zarchiwizowany*: Element został zarchiwizowany.
  - *Przeniesiony do kosza*: Element został przeniesiony do kosza.
- **Uwagi do wersji** Opcjonalne pole służące do identyfikacji tej wersji elementu
  w oknie historii wersji elementu.

### Karta Metadane

![Karta metadanych podczas edycji klienta banera](../../../pl/images/banners/banners-edit-client/02-metadata-tab.png)

- **Słowa kluczowe** Opcjonalne pole słów kluczowych. Należy je wprowadzać rozdzielone
  przecinkami (na przykład „koty, psy, zwierzęta”); można używać wielkich lub małych liter. (Na przykład „KOTY” będzie pasować do „koty” lub „Koty”). Słowa kluczowe można wykorzystywać na kilka sposobów:
  1.  Aby pomóc wyszukiwarkom i innym systemom sklasyfikować zawartość
      artykułu.
  2.  W połączeniu ze znacznikami banerów, aby wyświetlać określone banery na podstawie zawartości artykułu. Załóżmy na przykład, że masz jeden baner z reklamą produktów dla psów i inny baner z reklamą produktów dla kotów. Możesz wyświetlać baner dotyczący psów, gdy użytkownik przegląda artykuł związany z psami, oraz baner dotyczący kotów w przypadku artykułu związanego z kotami. Aby to zrobić:
      - Dodaj słowa kluczowe „pies” i „kot” do odpowiednich artykułów.
      - Dodaj znaczniki „pies” i „kot” do odpowiednich banerów w sekcji
        Banery: Edycja.
      - Ustaw parametr modułu banerów „Wyszukuj według znaczników” na „Tak” na
        liście Moduły witryny: Banery.
  3.  Wyłącznie w przypadku artykułów, w połączeniu z modułem Artykuły — Powiązane,
      aby wyświetlać artykuły zawierające co najmniej jedno wspólne słowo kluczowe. Na przykład jeśli bieżący wyświetlany artykuł zawiera słowa kluczowe „koty,
      psy, małpy”, w module „Artykuły — Powiązane” zostaną wyświetlone wszystkie inne artykuły zawierające co najmniej jedno z tych słów kluczowych.
- **Użyj własnego prefiksu** Określa, czy używać prefiksu banera, czy
  prefiksu klienta. Wybierz *Nie*, jeśli chcesz używać prefiksu klienta
  banera.
- **Prefiks słów kluczowych meta** Podczas dopasowywania słów kluczowych meta wyszukiwane są tylko słowa kluczowe meta z tymi opcjonalnymi prefiksami. Poprawia to wydajność.

*Tłumaczenie wykonane przez openai.com*