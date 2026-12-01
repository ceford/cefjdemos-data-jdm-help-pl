<!--
{
    "source": "https://docs.joomla.org/Help4.x:Permissions_for_Group",
    "title": "Uprawnienia dla grupy",
    "description": " ",
    "author": ""
}
-->

## Opis

Strona *Uprawnienia dla grupy* wyświetla raport uprawnień pokazujący dokładne 
uprawnienia dowolnej grupy użytkowników do wszystkich zasobów witryny. Jest przydatna
do debugowania problemów z dostępem użytkowników.

### Typowe elementy

Niektóre elementy tej strony zostały opisane w osobnych artykułach Pomocy:

* [Paski narzędzi](jdocmanual?article=help/common-elements/toolbars).
* [Filtry list](jdocmanual?article=help/common-elements/list-filters).
* [Nagłówki kolumn listy](jdocmanual?article=help/common-elements/list-column-headers).
* [Paginacja listy](jdocmanual?article=help/common-elements/list-pagination).

## Jak uzyskać dostęp

- Wybierz **Użytkownicy → Grupy** z menu administratora. Następnie...
  - Wybierz ikonę **Uprawnienia** dla określonej grupy z listy grup
    użytkowników.

## Zrzut ekranu

![uprawnienia użytkowników dla grupy](../../../pl/images/users/permissions-for-group/01-permissions-list.png)

Nad tabelą uprawnień znajdują się wybrane elementy przedstawiające uprawnienia dostępu
za pomocą ikon oznaczających *Dozwolone*, *Niedozwolone* i *Zabronione*. Legenda ikon znajduje się poniżej
tabeli. 

- **Logowanie do witryny** Czy użytkownicy należący do grupy mogą logować się do części frontowej witryny.
- **Logowanie do panelu administracyjnego** Czy użytkownicy należący do grupy mogą logować się do zaplecza witryny.
- **Logowanie do usług internetowych** Czy użytkownicy należący do grupy mogą uzyskiwać dostęp do interfejsu
  API usług internetowych Joomla za pomocą tokenu API superużytkownika.
- **Dostęp offline** Czy użytkownicy należący do grupy mogą uzyskiwać dostęp do części frontowej witryny, gdy jest
  ona w trybie offline.
- **Superużytkownik** Czy użytkownicy należący do grupy mogą wykonywać dowolne działania w całej witrynie,
  niezależnie od innych ustawień uprawnień.

### Nagłówki kolumn

Tabela zawierająca zasoby witryny pokazuje uprawnienia dla wybranej grupy.

- **Tytuł zasobu** Nazwa zasobu w języku naturalnym.
- **Nazwa zasobu** Wewnętrzna nazwa zasobu.
- **Konfigurowanie opcji** Czy użytkownicy należący do grupy mogą edytować
  opcje tego zasobu (z wyjątkiem uprawnień).
- **Dostęp do interfejsu administracyjnego** Czy użytkownicy należący do grupy mogą uzyskiwać dostęp do 
  interfejsu administracyjnego zasobu.
- **Tworzenie** Czy użytkownicy należący do grupy mogą tworzyć zawartość w zasobie.
- **Usuwanie** Czy użytkownicy należący do grupy mogą usuwać zawartość w zasobie.
- **Edycja** Czy użytkownicy należący do grupy mogą edytować zawartość w zasobie.
- **Edycja stanu** Czy użytkownicy należący do grupy mogą edytować stan zasobu.
- **Edycja własnych** Czy użytkownicy należący do grupy mogą edytować dowolną zawartość, której są właścicielami, w zasobie.
- **Edycja wartości pola dodatkowego** Czy użytkownicy należący do grupy mogą edytować dowolną
  wartość pola dodatkowego w zasobie.
- **LFT** Wartości lewe i prawe w hierarchii zagnieżdżenia. Są używane
  do zagnieżdżania i porządkowania zasobów.
- **ID** Jest to unikatowy numer identyfikacyjny tego elementu przypisywany
  automatycznie przez Joomla. Służy do wewnętrznej identyfikacji elementu
  i nie można go zmienić. 

*Tłumaczenie wykonane przez openai.com*