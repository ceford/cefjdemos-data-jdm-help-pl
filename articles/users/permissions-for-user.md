<!--
{
    "source": "https://docs.joomla.org/Help4.x:Permissions_for_User",
    "title": "Uprawnienia u\u017cytkownika",
    "description": " ",
    "author": ""
}
-->

## Opis

Strona *Uprawnienia użytkownika* wyświetla raport uprawnień pokazujący dokładne 
uprawnienia dowolnego użytkownika w odniesieniu do wszystkich zasobów witryny. Jest przydatna 
podczas diagnozowania problemów z dostępem użytkowników.

### Typowe elementy

Niektóre elementy tej strony zostały opisane w osobnych artykułach pomocy:

* [Paski narzędzi](jdocmanual?article=help/common-elements/toolbars).
* [Filtry listy](jdocmanual?article=help/common-elements/list-filters).
* [Nagłówki kolumn listy](jdocmanual?article=help/common-elements/list-column-headers).
* [Paginacja listy](jdocmanual?article=help/common-elements/list-pagination).

## Jak uzyskać dostęp

- Wybierz **Użytkownicy → Zarządzaj** z menu administratora. Następnie...
  - Wybierz przycisk **Uprawnienia** dla konkretnego użytkownika.

## Zrzut ekranu

![uprawnienia użytkowników dla użytkownika](../../../en/images/users/permissions-for-user/01-permissions-list.png)

Nad tabelą uprawnień znajdują się wybrane elementy pokazujące uprawnienia dostępu
za pomocą ikon oznaczających *Dozwolone*, *Niedozwolone* i *Zabronione*. Objaśnienie ikon znajduje się poniżej
tabeli. 

- **Logowanie do witryny** Czy użytkownik może logować się do interfejsu front-end witryny.
- **Logowanie do panelu administracyjnego** Czy użytkownik może logować się do zaplecza witryny.
- **Logowanie do usług internetowych** Czy użytkownik może uzyskać dostęp do interfejsu API usług internetowych Joomla
  za pomocą tokenu API superużytkownika.
- **Dostęp w trybie offline** Czy użytkownik może uzyskać dostęp do interfejsu front-end witryny, gdy
  jest ona offline.

### Nagłówki kolumn

Tabela zawierająca zasoby witryny pokazuje uprawnienia wybranego użytkownika.

- **Tytuł zasobu** Nazwa zasobu w zrozumiałej formie.
- **Nazwa zasobu** Wewnętrzna nazwa zasobu.
- **Superużytkownik** Czy użytkownik może wykonywać działania superużytkownika dla zasobu, 
  niezależnie od innych ustawień uprawnień.
- **Konfiguruj opcje** Czy użytkownik może edytować opcje zasobu (z wyjątkiem uprawnień).
- **Dostęp do interfejsu administracyjnego** Czy użytkownik może uzyskać dostęp do interfejsu administracyjnego 
  zasobu.
- **Tworzenie** Czy użytkownik może tworzyć treści w zasobie.
- **Usuwanie** Czy użytkownik może usuwać treści w zasobie.
- **Edycja** Czy użytkownik może edytować treści w zasobie.
- **Edycja stanu** Czy użytkownik może edytować stan zasobu.
- **Edycja własnych** Czy użytkownik może edytować treści w zasobie należące do dowolnego użytkownika.
- **Edycja wartości pola niestandardowego** Czy użytkownik może edytować dowolną
  wartość pola niestandardowego w zasobie.
- **LFT** Wartości lewe i prawe w hierarchii zagnieżdżenia. Są używane
  do zagnieżdżania i porządkowania zasobów.
- **ID** Jest to unikatowy numer identyfikacyjny tego elementu, przypisywany
  automatycznie przez Joomla. Służy do wewnętrznej identyfikacji elementu
  i nie można go zmienić. 

*Przetłumaczone przez openai.com*