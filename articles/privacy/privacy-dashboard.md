<!--
{
    "source": "https://docs.joomla.org/Help4.x:Privacy_Dashboard",
    "title": "Panel prywatno\u015bci",
    "description": " ",
    "author": ""
}
-->

## Opis

Strona *Panel prywatności* zawiera listę typów żądań dotyczących prywatności użytkowników, ich statusów oraz 
liczby żądań.

### Samouczki

- [Zarys prywatności — zawartość i przebieg pracy](https://docs.joomla.org/Help4.x:Components_Privacy_Outline/en)
- [Zestaw narzędzi prywatności](https://docs.joomla.org/J3.x:Privacy/en)
  (szczegółowy samouczek z Joomla 3)
- [Przebieg obsługi żądań dotyczących informacji](https://docs.joomla.org/J3.x:Information_Request_Workflow_in_Privacy_Component/en)
  (szczegółowy samouczek z Joomla 3)

## Jak uzyskać dostęp

- Wybierz **Użytkownicy → ikonę Panel prywatności** z menu administratora.

## Zrzut ekranu

![panel prywatności](../../../pl/images/privacy/privacy-dashboard/01-information.png)

## Panele pulpitu

### Stan prywatności

- **Opublikowana polityka prywatności** Informuje, czy polityka prywatności jest dostępna. Przejdź
  do *Wtyczki → System - Zgoda na prywatność* i wybierz swój artykuł dotyczący prywatności.
  Po opublikowaniu możesz edytować artykuł polityki prywatności na tej stronie.
- **Opublikowana pozycja menu formularza żądania** Informuje, czy pozycja menu (która umożliwia
  użytkownikom wysyłanie żądań) jest opublikowana czy nieopublikowana. Aby ją utworzyć, przejdź
  do Menu → Dodaj nową pozycję menu → Typ pozycji menu: Utwórz żądanie. Po opublikowaniu możesz edytować
  swoją pozycję menu na tym ekranie.
- **Zaległe pilne żądania** Liczba pilnych żądań, które są
  starsze niż liczba dni ustawiona w opcjach komponentu (od 10 do
  29 dni).
- **Wysyłanie poczty włączone**
- **Szyfrowanie połączenia z bazą danych**

### Żądania dotyczące prywatności

- **Typ żądania** Wyświetla dwa różne typy żądań
  - *Eksport*, gdy użytkownik wysłał żądanie wyeksportowania swoich danych
  - *Usunięcie*, gdy użytkownik wysłał żądanie usunięcia.
- **Status** Wyświetla status żądania
  - *Nieprawidłowe*, gdy superużytkownik unieważnił żądanie
  - *Oczekujące*, gdy użytkownik wysłał żądanie, ale nie potwierdził go
    jeszcze. Użytkownicy mają 2 sposoby potwierdzenia: odwiedzając adres URL
    podany w wiadomości e-mail wysłanej do użytkownika lub kopiując token z
    wiadomości e-mail i wklejając go do formularza pod podanym adresem URL. Token jest
    ważny przez 24 godziny.
  - *Potwierdzone*, gdy użytkownik potwierdził swoje żądanie.
  - *Ukończone*, gdy superużytkownik zrealizował żądanie
- **\# żądań** Wyświetla liczbę żądań każdego typu. Ten
  blok wyświetla również łączną liczbę żądań oraz liczbę aktywnych żądań

## Wskazówki

- Wybierz typ żądania, aby wyświetlić listę żądań tego typu.

*Przetłumaczone przez openai.com*