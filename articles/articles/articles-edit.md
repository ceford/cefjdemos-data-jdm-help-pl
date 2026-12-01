<!--
{
    "source": "https://docs.joomla.org/Help4.x:Articles:_Edit",
    "title": "Artyku\u0142y: edycja",
    "description": " ",
    "author": ""
}
-->

## Opis

Ta strona służy do dodawania nowego artykułu lub edytowania istniejącego artykułu, zwykle
przy użyciu edytora WYSIWYG. Domyślnym edytorem jest TinyMCE, ale jeśli zainstalowano
inne edytory, domyślny edytor może zostać ustawiony na inny dla całej witryny
lub dla poszczególnych użytkowników.

### Wspólne elementy

Niektóre aspekty tej strony opisano w osobnych artykułach pomocy:

* [Paski narzędzi](jdocmanual?article=help/common-elements/toolbars).
* [Karta schematu](jdocmanual?article=help/common-elements/edit-schema).
* [Karta publikowania](jdocmanual?article=help/common-elements/edit-publishing).
* [Karta powiązań](jdocmanual?article=help/common-elements/edit-associations).
* [Karta uprawnień](jdocmanual?article=help/common-elements/edit-permissions).
* [Okno historii wersji](jdocmanual?article=help/common-elements/edit-version-history).

Lub w artykułach dla użytkowników:

* [Dodawanie obrazu do artykułu](jdocmanual?article=user/articles/adding-an-image-to-an-article)

## Jak uzyskać dostęp

* Wybierz **Treść → Artykuły** z menu administratora. Lub...
* Wybierz **Artykuły** z pulpitu głównego. Następnie...
    * Wybierz istniejący **Tytuł** artykułu na liście, aby go edytować. Lub...
    * Wybierz przycisk **Nowy** na pasku narzędzi, aby utworzyć nowy artykuł.
Nowy artykuł można również utworzyć, wybierając ikonę **+** w menu lub
na pulpicie głównym.

## Zrzut ekranu

![Zrzut ekranu edycji artykułu](../../../pl/images/articles/articles-edit/01-content-tab.png)

## Pola formularza

- **Tytuł** Tytuł tego artykułu.
- **Alias** Wewnętrzna nazwa tego artykułu. Zwykle można pozostawić
  to pole puste, a Joomla wypełni je domyślną wartością na podstawie tytułu,
  ale zapisaną małymi literami i z myślnikami zamiast spacji.

### Karta treści

#### Lewy panel

- **Tekst artykułu** W tym miejscu wpisujesz treść artykułu.
    Joomla zawiera 3 edytory; powyżej wyświetlany jest domyślny edytor
    Editor - TinyMCE.

    Lista rozwijana Treść CMS umożliwia utworzenie łącza do artykułu,
    kontaktu, pola, obrazu multimedialnego, menu, modułu, podziału strony
    lub podziału typu Więcej.

    Symbol wielokropka (<span class="icon-ellipsis-h"></span>) przełącza widoczność
    dodatkowych narzędzi.
- **Przełącz edytor** Przycisk poniżej okna edycji umożliwia przełączanie
    między edytorem TinyMCE a brakiem edytora. Pozwala to wyświetlić i
    czasami naprawić kod HTML.

#### Prawy panel

- **Status** Status publikacji tego artykułu.
  - *Opublikowany* Artykuł jest widoczny w części frontowej witryny.
  - *Nieopublikowany* Artykuł nie będzie widoczny dla gości w części
    frontowej witryny. Może być widoczny dla zalogowanych użytkowników,
    którzy mają uprawnienia do edycji stanu artykułu.
  - *Zarchiwizowany* Artykuł nie będzie już wyświetlany w pozycjach menu ani na liście kategorii.
  - *Przeniesiony do kosza* Artykuł został usunięty z witryny, ale nadal znajduje się w bazie danych.
- **Kategoria** Wybierz kategorię dla tego artykułu.
- **Wyróżniony** Wybierz Tak, jeśli artykuł ma być wyświetlany w wyróżnionej pozycji menu.
- **Dostęp** Wybierz poziom dostępu do wyświetlania tego artykułu. Poziomy
  dostępu zależą od ustawień w sekcji Użytkownicy: Poziomy dostępu.
- **Język** Wybierz język tego artykułu. Pozostaw domyślną wartość
  „Wszystkie”, jeśli nie używasz funkcji wielojęzyczności.
- **Tagi** Przypisz tagi do tego artykułu. Możesz wybrać tag ze
  wstępnie zdefiniowanej listy lub
  wprowadzić nowy tag, wpisując jego nazwę w polu i naciskając Enter.
- **Notatka** Służy zwykle do użytku administratora (na przykład
  do udokumentowania informacji o tym artykule) i nie jest wyświetlana
  w części frontowej.
- **Notatka wersji** Opcjonalne pole służące do identyfikowania wersji tego
  artykułu w historii wersji artykułu.

### Karta obrazów i łączy

**Uwaga:** Ta karta może być ukryta w sekcji *Artykuł: Opcje* przez użytkownika z
uprawnieniami administratora. Umożliwia wyświetlanie obrazów i łączy w artykułach przy użyciu
standaryzowanych układów.

![Karta obrazów i łączy podczas edycji artykułu](../../../pl/images/articles/articles-edit/02-images-and-links-tab.png)

#### Obraz wprowadzenia

- **Obraz wprowadzenia** Kliknij przycisk Wybierz, aby wybrać obraz, który ma być
  wyświetlany w stałym miejscu w tekście wprowadzającym tego artykułu. Spowoduje to
  otwarcie okna umożliwiającego wybranie obrazu z folderu obrazów.
- **Opis obrazu (tekst alternatywny)** Ustaw atrybut alt dla tego
  obrazu. Kilka słów opisowych dla czytników ekranowych.
- **Brak opisu** Zaznacz w rzadkim przypadku obrazu pełniącego wyłącznie funkcję dekoracyjną. Pamiętaj, że jeśli opis obrazu jest pusty, a pole wyboru Brak opisu nie jest zaznaczone, obraz nie będzie spełniał kryteriów dostępności. Jeśli opis obrazu jest obecny, to pole wyboru nie ma wpływu.
- **Klasa obrazu** Dodaj dowolną klasę CSS do niestandardowego stylu.
  Na przykład do ustalenia położenia obrazu użyj float-start lub float-end.
- **Podpis** Utwórz podpis dla tego obrazu.

#### Obraz pełnego artykułu

- **Obraz pełnego artykułu** Kliknij przycisk Wybierz, aby wybrać obraz, który
  ma być wyświetlany w stałym miejscu w pełnym tekście tego artykułu.
  Spowoduje to otwarcie okna umożliwiającego wybór obrazu z folderu
  obrazów.
- **Opis obrazu (tekst alternatywny)** Ustaw atrybut alt dla tego
  obrazu. Kilka słów opisu dla czytników ekranowych.
- **Brak opisu** Zaznacz w rzadkim przypadku obrazu wyłącznie
  dekoracyjnego. Pamiętaj, że jeśli opis obrazu jest pusty, a pole
  wyboru Brak opisu nie jest zaznaczone, obraz nie będzie spełniał
  kryteriów dostępności. Jeśli opis obrazu jest obecny, to pole wyboru
  nie ma wpływu.
- **Klasa obrazu** Dodaj dowolną klasę CSS do niestandardowego
  stylowania. Na przykład do określenia położenia obrazu użyj
  float-start lub float-end.
- **Podpis** Wprowadź opcjonalny podpis tego obrazu.

#### Łącze A

- **Łącze A** Adres URL pierwszego łącza, które ma być wyświetlane w
  stałym miejscu w tekście artykułu. Może to być pełny adres URL do
  zewnętrznej witryny lub łącze do strony w tej samej witrynie.
- **Tekst łącza A** Tekst używany dla łącza A. Jeśli pozostanie pusty,
  zostanie wyświetlony adres URL.
- **Docelowe okno adresu URL** Ustawia domyślną wartość celu dla
  pierwszego łącza w tym artykule. Dostępne opcje:
  - *Otwórz w oknie nadrzędnym* Otwiera łącze w głównym oknie
    przeglądarki, zastępując bieżący artykuł Joomla.
  - *Otwórz w nowym oknie* Otwiera łącze w nowym oknie przeglądarki.
  - *Otwórz w wyskakującym oknie* Otwiera łącze w wyskakującym oknie
    przeglądarki (bez pełnego zestawu elementów nawigacyjnych).
  - *Modalne* Otwiera łącze w modalnym wyskakującym oknie. Od Joomla 6
    łącze może prowadzić do zewnętrznego źródła lub do ukrytego tekstu w
    bieżącym artykule. W poniższym przykładzie lokalnym celem łącza
    byłoby *#my-popup-target*, a tekstem łącza dowolny odpowiedni tekst:
    ```html
    <div class="hidden">
        <div id="my-popup-target">
            <p class="p-3">Lorem ipsum dolor sit amet, cu vis velit signiferumque, eos no possim mollis facilisi.</p>
        </div>
    </div>
    ```

#### Łącze B, łącze C

- Te same opcje co dla łącza A.

### Karta Opcje

**Uwaga**: Ta karta może zostać ukryta przez użytkownika z uprawnieniami
administratora w sekcji Artykuł: Opcje. Zawiera zestaw opcji służących do
określania sposobu wyświetlania tego artykułu w części witryny dostępnej
dla użytkowników.

![Karta Opcje](../../../pl/images/articles/articles-edit/03-options-tab.png)

#### Układ

- **Układ** Użyj układu z dostarczonego widoku artykułu lub nadpisania w
  szablonach.
- **Tytuł** Pokaż tytuł artykułu.
- **Tytuły jako łącza** Pokaż tytuł jako łącze do artykułu.
- **Tagi** Wprowadź tagi tego artykułu. Wybierz istniejące tagi,
  wpisując kilka pierwszych liter, lub utwórz nowe tagi, wpisując je
  tutaj.
- **Tekst wprowadzający**
  - *Pokaż* Tekst wprowadzający artykułu będzie wyświetlany na stronie
    zawierającej cały artykuł.
  - *Ukryj* Na stronie zawierającej cały artykuł będzie wyświetlana
    tylko część artykułu znajdująca się za podziałem Czytaj więcej.
- **Położenie informacji o artykule**
  - *Powyżej* Umieszcza blok informacji o artykule nad tekstem.
  - *Poniżej* Umieszcza blok informacji o artykule pod tekstem.
  - *Podziel* Dzieli blok informacji o artykule na 2 oddzielne bloki.
    Jeden blok znajduje się nad tekstem, a drugi pod nim.
- **Tytuł informacji o artykule** Wyświetla „Szczegóły” nad blokiem
  informacji o artykule.

#### Kategoria

- **Kategoria** Pokaż tytuł kategorii artykułu.
- **Kategoria jako łącze** Pokaż tytuł jako łącze do tej kategorii.
- **Kategoria nadrzędna** Pokaż tytuł kategorii nadrzędnej artykułu.
- **Kategoria nadrzędna jako łącze** Pokaż tytuł jako łącze do tej
  kategorii.

#### Powiązania

- **Powiązania** Pokaż powiązane flagi lub kod języka. Tylko dla witryn
  wielojęzycznych.

#### Autor

- **Autor** Pokaż autora artykułu.
- **Łącze do strony kontaktowej autora** Pokaż go jako łącze do układu
  kontaktowego tego autora. Uwaga: autor musi być skonfigurowany jako
  kontakt.

#### Data

- **Data utworzenia** Pokaż datę utworzenia artykułu.
- **Data modyfikacji** Pokaż datę modyfikacji artykułu.
- **Data publikacji** Pokaż datę rozpoczęcia publikowania artykułu.

#### Opcje

- **Nawigacja** Pokaż łącza nawigacyjne *Poprzedni* i/lub *Następny*
  podczas wyświetlania strony zawierającej cały artykuł.
- **Wyświetlenia** Pokaż liczbę wyświetleń artykułu przez użytkowników.
- **Łącza dla osób bez uprawnień** Jeśli wybrano Tak, tekst wprowadzający
  ograniczonych artykułów będzie wyświetlany. Kliknięcie łącza Czytaj
  więcej będzie wymagało zalogowania się, aby wyświetlić pełną treść
  artykułu.
- **Położenie łączy**
  - *Powyżej* Łącza są wyświetlane nad treścią.
  - *Poniżej* Łącza są wyświetlane pod treścią.
- **Tekst Czytaj więcej** Dostosuj tekst wyświetlany zamiast domyślnego
  sformułowania „Czytaj więcej”.
- **Tytuł strony w przeglądarce** Tekst tytułu strony w przeglądarce,
  który ma być używany podczas wyświetlania artykułu za pomocą elementu
  menu niebędącego artykułem. Jeśli pozostanie pusty, zostanie użyty
  tytuł artykułu.

### Zakładka Pól

Ta sekcja pokazuje pola niestandardowe zdefiniowane dla tego artykułu. Są to pola,
które nie zostały przypisane do grupy pól. Każda grupa pól, jeśli została
zdefiniowana, pojawi się jako osobna zakładka.

![Zakładka Pól](../../../pl/images/articles/articles-edit/04-fields-tab.png)

### Zakładka Konfiguracja ekranu edycji

**Uwaga:** Administrator z odpowiednimi uprawnieniami może ukryć tę zakładkę w
opcjach artykułu.

![Zakładka Konfiguracja ekranu edycji](../../../pl/images/articles/articles-edit/05-configure-edit-screen-tab.png)

- **Opcje publikowania** Jeśli wybrano Ukryj, zakładka Opcje publikowania
  nie będzie wyświetlana w zapleczu. Oznacza to, że użytkownicy zaplecza nie będą
  mogli edytować pól na tej zakładce. Pola te zawsze będą miały wartości domyślne.
- **Opcje artykułu** Jeśli wybrano Ukryj, zakładka Opcje artykułu
  nie będzie wyświetlana w zapleczu. Oznacza to, że użytkownicy zaplecza nie będą
  mogli edytować pól na tej zakładce. Pola te zawsze będą miały wartości domyślne.
- **Obrazy i odnośniki administratora** Jeśli wybrano Tak, zostanie wyświetlona
  zakładka Obrazy i odnośniki.
- **Obrazy i odnośniki w witrynie** Jeśli wybrano Tak, zakładka Obrazy i odnośniki
  będzie wyświetlana na ekranie edytora artykułów w witrynie.

## Wskazówki

- Istnieją 2 metody wstawiania obrazu do artykułu za pomocą edytora TinyMCE.
  1. Lista rozwijana *Treść CMS* zapewnia dostęp do ekranu Mediów.
  2. Lista rozwijana *Wstaw* zawiera prosty formularz, który wymaga adresu URL
    obrazu. Służy on do wstawiania obrazów zewnętrznych.
- Wstawienie *Czytaj więcej* oszczędza miejsce na dowolnej stronie układu Wyróżnione
  lub Blog, wyświetlając tylko pierwszą część artykułu. Wstawienia *Podział strony*
  zapewniają wielostronicową nawigację w przypadku długich artykułów. W razie potrzeby
  obu można użyć w jednym artykule. Na przykład podział *Czytaj więcej* można umieścić
  po pierwszym akapicie, a podziały *Podział strony* po kolejnych grupach akapitów,
  aby utworzyć artykuł wielostronicowy. Na stronie Wyróżnione lub Blog nie będzie
  wyświetlana nawigacja między stronami, dopóki użytkownik nie wybierze odnośnika
  Czytaj więcej. W tym momencie zostanie wyświetlony spis treści artykułu zawierający
  odnośniki do każdej strony.

*Przetłumaczone przez openai.com*