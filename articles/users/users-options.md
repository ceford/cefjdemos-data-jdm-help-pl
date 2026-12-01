<!--
{
    "source": "https://docs.joomla.org/Help4.x:Users:_Options",
    "title": "U\u017cytkownicy: Opcje",
    "description": " ",
    "author": ""
}
-->

## Opis

Strona *Użytkownicy: Opcje* służy do ustawiania globalnych opcji dla wszystkich użytkowników, 
w tym:

- Captcha,
- zezwalania na rejestrację i typu rejestracji,
- domyślnej grupy użytkowników dla nowych użytkowników,
- licznika resetowania hasła lub nazwy użytkownika,
- powiadomienia e-mail dla administracji o rejestracji nowego użytkownika i nie tylko.

## Jak uzyskać dostęp

* Wybierz **Witryna → Użytkownicy** z *Pulpitu głównego*. Lub...
* Wybierz **Użytkownicy → Zarządzaj** z menu administratora. Następnie...
* Wybierz przycisk **Opcje** na pasku narzędzi

## Zrzut ekranu

![karta opcji użytkowników](../../../pl/images/users/users-options/01-user-options-tab.png)

## Pola formularza

### Karta Opcje użytkownika

- **Zezwalaj na rejestrację użytkowników**
  - *Tak* Użytkownicy mogą rejestrować się w części frontowej witryny, korzystając z łącza
    *Utwórz konto* dostępnego w formularzu logowania.
  - *Nie* Łącze *Utwórz konto* nie będzie wyświetlane.
- **Grupa rejestracji nowych użytkowników** Grupa, do której użytkownicy są przypisywani domyślnie podczas rejestracji w witrynie. Domyślnie jest to *Zarejestrowani*.
- **Grupa użytkowników gościnnych** Grupa, do której przypisywani są goście
  (goście to osoby odwiedzające witrynę, które nie są zalogowane). Możliwe jest
  tworzenie w witrynie treści widocznych dla gości, ale niewidocznych
  dla zalogowanych użytkowników.
- **Wyślij hasło** Jeśli ustawiono *Tak*, pierwsze hasło użytkownika zostanie
  wysłane użytkownikowi w wiadomości e-mail rejestracyjnej.
- **Aktywacja konta nowego użytkownika**
  - *Brak* Konto użytkownika będzie od razu aktywne i nie będzie wymagane żadne działanie.
  - *Użytkownik* Użytkownik otrzyma wiadomość e-mail z łączem aktywacyjnym.
    Konto zostanie aktywowane po wybraniu przez użytkownika łącza aktywacyjnego.
  - *Administrator* Użytkownik otrzyma wiadomość e-mail z łączem aktywacyjnym.
    Po wybraniu tego łącza przez użytkownika administrator witryny otrzyma
    powiadomienie e-mail z prośbą o aktywację konta użytkownika.
- **Wyślij wiadomość e-mail do administratorów** Wysyła powiadomienie e-mail do
  administratorów, gdy opcja *Aktywacja konta nowego użytkownika* jest ustawiona na *Brak* lub *Użytkownik*.
- **Captcha** Wtyczka Captcha używana podczas rejestracji konta użytkownika, przypominania hasła użytkownika i przypominania nazwy użytkownika.
- **Parametry użytkownika części frontowej**
  - *Pokaż* Użytkownicy będą mogli modyfikować ustawienia podstawowe w części frontowej witryny.
  - *Ukryj* Użytkownik nie będzie mógł zmieniać tych ustawień.
- **Język części frontowej** Pokaż lub ukryj język witryny. ...
- **Zmień nazwę użytkownika** Zezwalaj użytkownikowi na zmianę nazwy użytkownika.

### Karta Opcje domen e-mail

![karta domen e-mail w opcjach użytkowników](../../../pl/images/users/users-options/02-email-domain-options-tab.png)

- **Nazwa domeny** Wprowadź listę dozwolonych i niedozwolonych domen e-mail.
  Domyślnie wszystkie domeny są dozwolone. Obsługiwane są symbole wieloznaczne (\*). Na przykład:
  - \* (gwiazdka): Zezwala na wszystkie domeny lub blokuje wszystkie domeny
  - \*.com: Zezwala na wszystkie domeny „.com” lub blokuje wszystkie domeny „.com”
  - \*.joomla.org: Zezwala na wszystkie subdomeny „joomla.org” lub blokuje wszystkie subdomeny „joomla.org”.
- **Reguła** Wybierz, czy zezwolić na domenę, czy jej zabronić.

### Karta Opcje hasła

![karta opcji hasła w opcjach użytkowników](../../../pl/images/users/users-options/03-password-options-tab.png)

- **Maksymalna liczba resetowań** Maksymalna liczba dozwolonych resetowań hasła
  w określonym przedziale czasu. Zero oznacza brak limitu.
- **Czas resetowania** Okres, w godzinach, dla licznika resetowania.
- **Minimalna długość** Ustaw minimalną długość hasła.
- **Minimalna liczba cyfr** Ustaw minimalną liczbę cyfr, które muszą być
  zawarte w haśle.
- **Minimalna liczba symboli** Ustaw minimalną liczbę symboli (takich jak !@#\$)
  wymaganych w haśle.
- **Minimalna liczba wielkich liter** Ustaw minimalną liczbę wielkich liter
  wymaganych w haśle.
- **Minimalna liczba małych liter** Ustaw minimalną liczbę małych liter
  wymaganych w haśle.

### Karta uwierzytelniania wieloskładnikowego

![karta uwierzytelniania wieloskładnikowego opcji użytkowników](../../../pl/images/users/users-options/04-multi-factor-authentication-tab.png)

- **Dozwolone pozycje modułów interfejsu użytkownika** Podczas wyświetlania strony uwierzytelniania wieloskładnikowego w interfejsie użytkownika wszystkie moduły będą ukryte z wyjątkiem tych znajdujących się na wybranych tutaj pozycjach.
- **Pokaż tytuł w interfejsie użytkownika** Wyświetlać tytuł na stronie weryfikacji uwierzytelniania wieloskładnikowego w interfejsie użytkownika? Należy pamiętać, że tytuł jest zawsze wyświetlany na zapleczu. Jeśli chcesz zmienić tytuł, zastąp klucz językowy `COM_USERS_HEADING_MFA` za pomocą funkcji Języki: Nadpisywanie.
- **Dozwolone pozycje modułów zaplecza** Podczas wyświetlania strony uwierzytelniania wieloskładnikowego na zapleczu wszystkie moduły będą ukryte z wyjątkiem tych znajdujących się na wybranych tutaj pozycjach. Należy pamiętać, że moduły na pozycji `title` są zawsze wyświetlane: jest to wymagane do wyświetlenia ikony i tytułu strony zaplecza.
- **Wyłącz uwierzytelnianie wieloskładnikowe** Każdy użytkownik należący do *dowolnej* z wybranych grup użytkowników będzie zwolniony z uwierzytelniania wieloskładnikowego. Nawet jeśli skonfigurował metody uwierzytelniania wieloskładnikowego, nie będzie proszony o ich użycie podczas logowania ani nie będzie mógł ich wyświetlać, usuwać lub zmieniać ich konfiguracji.
- **Wymuś uwierzytelnianie wieloskładnikowe** Każdy użytkownik należący do *dowolnej* z wybranych grup użytkowników będzie musiał włączyć uwierzytelnianie wieloskładnikowe, zanim będzie mógł korzystać z witryny.
- **Styl szablonu interfejsu użytkownika** Wybierz styl szablonu interfejsu użytkownika, który ma być używany na stronie uwierzytelniania wieloskładnikowego. Wybierz *Użyj domyślnego*, aby użyć domyślnego stylu szablonu witryny.
- **Uwierzytelnianie wieloskładnikowe po cichym logowaniu** Czy użytkownik musi przejść uwierzytelnianie wieloskładnikowe po cichym zalogowaniu użytkownika? Ciche logowania to logowania, które nie wymagają nazwy użytkownika i hasła, na przykład funkcja Zapamiętaj mnie, WebAuthn itp.
- **Typy odpowiedzi uwierzytelniania cichego logowania (dla ekspertów)** Dla ekspertów. Rozdzielana przecinkami lista typów odpowiedzi uwierzytelniania Joomla, które są uznawane za ciche logowania. Domyślnie są to `cookie` (funkcja Zapamiętaj mnie) i `passwordless` (WebAuthn).
- **Wprowadź nowych użytkowników** Jeśli użytkownik nie skonfigurował jeszcze uwierzytelniania wieloskładnikowego, a ta opcja jest włączona, zostanie przekierowany na stronę konfiguracji uwierzytelniania wieloskładnikowego lub na niestandardowy adres URL ustawiony poniżej. Ma to być prosty sposób na poinformowanie użytkowników, że uwierzytelnianie wieloskładnikowe jest opcją w witrynie.
- **Niestandardowy adres URL przekierowania** Jeśli pole nie jest puste, po włączeniu powyższej opcji nastąpi przekierowanie na ten adres URL zamiast na stronę konfiguracji uwierzytelniania wieloskładnikowego. Ostrzeżenie: musi to być adres URL znajdujący się w witrynie. Nie można zalogować się za pomocą zewnętrznego odnośnika ani do innej subdomeny.

### Karta historii notatek użytkownika

![karta historii notatek użytkownika opcji użytkowników](../../../pl/images/users/users-options/05-user-notes-history-tab.png)

- **Włącz wersje** Zapisuj historię wersji notatek użytkownika.
- **Maksymalna liczba wersji** Maksymalna liczba wersji przechowywanych dla notatki użytkownika. Jeśli notatka użytkownika zostanie zapisana, a maksymalna liczba wersji zostanie osiągnięta, najstarsza wersja zostanie automatycznie usunięta. Jeśli ustawiono wartość 0, wersje nigdy nie będą automatycznie usuwane.

### Karta masowej wysyłki wiadomości do użytkowników

![karta masowej wysyłki wiadomości do użytkowników opcji użytkowników](../../../pl/images/users/users-options/06-mass-mail-users-tab.png)

- **Prefiks tematu** Wprowadź opcjonalny tekst, który zostanie automatycznie dodany przed tematem masowej wiadomości e-mail.
- **Sufiks treści wiadomości** Wprowadź opcjonalny tekst, który zostanie automatycznie dodany po treści wiadomości e-mail (na przykład podpis).

### Karta integracji

![karta integracji opcji użytkowników](../../../pl/images/users/users-options/07-integration-tab.png)

- **Włącz pola niestandardowe** Włącz tworzenie pól niestandardowych.

## Wskazówki

Jeśli jesteś początkującym użytkownikiem, pozostaw tutaj wartości domyślne,
dopóki nie dowiesz się więcej o korzystaniu z opcji globalnych.

*Przetłumaczone przez openai.com*