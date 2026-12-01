<!--
{
    "source": "https://docs.joomla.org/Help4.x:Users:_Edit_Profile",
    "title": "U\u017cytkownicy: Nowy lub edytuj",
    "description": " ",
    "author": ""
}
-->

## Opis

Strona *Użytkownicy: Nowy lub edytuj* służy do tworzenia nowego użytkownika lub edytowania istniejącego
użytkownika.

### Wspólne elementy

Niektóre elementy tej strony zostały opisane w osobnych artykułach pomocy:

* [Paski narzędzi](jdocmanual?article=help/common-elements/toolbars).

## Jak uzyskać dostęp

Aby edytować istniejącego użytkownika:

- Wybierz **Użytkownicy → Zarządzaj** z menu administratora. Następnie...
  - Wyszukaj wymaganego użytkownika i wybierz odnośnik z jego nazwą w kolumnie
    **Nazwa**.

Aby utworzyć nowego użytkownika:

- Wybierz **Użytkownicy → Zarządzaj** z menu administratora. Następnie...
  - Wybierz przycisk **Nowy** na pasku narzędzi.
- Lub... Wybierz **Użytkownicy → Zarządzaj → Ikona plusa** z menu
  administratora.
- Lub... Wybierz **Użytkownicy → Ikona pulpitu** z menu administratora.
  Następnie...
  - Wybierz ikonę **Plusa** w panelu Użytkownicy.
- Lub... Wybierz **Pulpit główny → Panel witryny → Ikona plusa użytkowników**,
  zaczynając od menu administratora.

## Zrzut ekranu

![karta szczegółów edycji użytkownika](../../../pl/images/users/users-new-or-edit/01-account-details-tab.png)

## Pola formularza

### Szczegóły konta

- **Nazwa** Wprowadź nazwę użytkownika.
- **Nazwa logowania** Wprowadź nazwę logowania (nazwę użytkownika).
- **Hasło** Wprowadź (nowe) hasło. Chociaż to pole nie jest wymagane, użytkownik nie będzie mógł się zalogować, jeśli nie zostanie ustawione hasło.
- **Potwierdź hasło** Wprowadź ponownie hasło z powyższego pola,
  aby je zweryfikować. To pole jest wymagane po wypełnieniu pola Nowe
  hasło.
- **E-mail** Wprowadź adres e-mail użytkownika.
- **Data rejestracji** Data rejestracji użytkownika.
- **Data ostatniej wizyty** Data ostatniej wizyty użytkownika w witrynie.
- **Data ostatniego resetowania** Data i czas ostatniego resetowania hasła.
- **Liczba resetowań hasła** Liczba resetowań hasła od rozpoczęcia
  ostatniego resetowania.
- **Odbieraj wiadomości systemowe** (*Tak*/*Nie*) Jeśli ustawiono Tak, użytkownik będzie
  otrzymywać wiadomości systemowe.
- **Status użytkownika** (*Zablokowany*/*Włączony*) Włącz lub zablokuj tego użytkownika.
- **Wymagaj resetowania hasła** (*Tak*/*Nie*) Jeśli ustawiono Tak, użytkownik będzie
  musiał zresetować hasło przy następnym logowaniu do witryny.
- **ID** Numer rekordu w bazie danych.

### Karta przypisanych grup użytkownika

![karta przypisanych grup użytkownika podczas edycji użytkownika](../../../pl/images/users/users-new-or-edit/02-assigned-user-groups-tab.png)

Domyślnie jest to *Zarejestrowany*, ale można to zmienić na stronie *Użytkownik: Opcje*.

### Ustawienia podstawowe

![karta podstawowych ustawień edycji użytkownika](../../../pl/images/users/users-new-or-edit/03-basic-settings-tab.png)

- **Styl szablonu zaplecza** Wybierz styl szablonu interfejsu zaplecza administratora.
  Wpłynie to tylko na tego użytkownika.
- **Język zaplecza** Wybierz język interfejsu zaplecza administratora.
  Wpłynie to tylko na tego użytkownika.
- **Język witryny** Wybierz język interfejsu witryny.
  Wpłynie to tylko na tego użytkownika.
- **Edytor** Wybierz edytor dla tego użytkownika. Domyślnie jest to TinyMCE, chyba że
  zmieniono to w konfiguracji globalnej.
- **Strefa czasowa** Dostępna jest długa lista stref czasowych uporządkowanych według
  kontynentów, przy czym Europa znajduje się pod koniec. Domyślna strefa czasowa witryny jest ustawiana w
  konfiguracji globalnej.

### Ustawienia dostępności

![karta ustawień dostępności edycji użytkownika](../../../pl/images/users/users-new-or-edit/04-accessibility-settings-tab.png)

- **Tryb monochromatyczny** Tak/Nie
- **Wysoki kontrast** Tak/Nie
- **Wyróżniaj odnośniki** Tak/Nie
- **Zwiększ rozmiar czcionki** Tak/Nie

### Opcje dziennika działań użytkowników

Ta karta jest dostępna tylko dla superużytkowników!

- **Wysyłaj powiadomienia o dzienniku działań użytkowników** Jeśli ustawiono Tak,
  użytkownik będzie otrzymywać powiadomienia o dzienniku działań użytkowników pocztą e-mail.
- **Wybierz zdarzenia, o których mają być wysyłane powiadomienia** Wybierz powiadomienia z dziennika działań użytkowników,
  które mają być wysyłane pocztą e-mail.

### Logowanie W3C Web Authentication (WebAuthn)

Ta karta jest dostępna tylko wtedy, gdy witryna jest otwierana przy użyciu protokołu https. Aby skonfigurować
logowanie bez hasła, potrzebujesz urządzenia sprzętowego dostępnego w Amazonie
i podobnych sklepach za około 15 GBP lub urządzenia z rozpoznawaniem odcisku palca albo twarzy,
bądź podobnym oprogramowaniem biometrycznym. Możesz dodać więcej niż jeden
moduł uwierzytelniający. Po skonfigurowaniu możesz logować się, klikając przycisk
uwierzytelniania internetowego w formularzu logowania, a następnie naciskając przycisk na
urządzeniu po wyświetleniu monitu.

Ta karta jest widoczna, ale nie można jej używać w formularzu edycji użytkownika, ponieważ
logowanie bez hasła może skonfigurować wyłącznie sam użytkownik za pośrednictwem
formularza Edytuj profil.

### Token API Joomla

Ta karta służy do zarządzania tokenami bezpieczeństwa używanymi do uwierzytelniania
w aplikacji Joomla API (zdalnego dostępu do witryny). Jeśli nie masz pewności, do czego to służy,
prawdopodobnie tego nie potrzebujesz i możesz bezpiecznie zignorować te ustawienia.

Token jest widoczny tylko dla własnego konta.

### Uwierzytelnianie wieloskładnikowe

![karta uwierzytelniania wieloskładnikowego podczas edycji użytkownika](../../../pl/images/users/users-new-or-edit/05-multi-factor-authentication-tab.png)

Ta karta umożliwia ustawienie co najmniej jednej metody, aby zezwolić na dostęp do
konta po zalogowaniu się za pomocą nazwy użytkownika i hasła. Jest dostępna tylko
podczas edytowania własnego profilu. Dostępnych jest kilka metod. Jeśli z dowolnego
powodu utracisz dostęp do jednej z metod, możesz wybrać inną metodę na ekranie
weryfikacji po zalogowaniu. Alternatywne metody muszą być skonfigurowane wcześniej!

#### Kody zapasowe

Ta metoda generuje zestaw numerów, które można zapisać lub wydrukować. Każdego
numeru można użyć tylko raz, dlatego pamiętaj, aby po użyciu zaktualizować listę.

#### Kod weryfikacyjny

Dodatkowy formularz do wypełnienia z alternatywnymi metodami konfigurowania
kodu. Zapoznaj się z nim i kliknij przycisk Anuluj, jeśli zdecydujesz się
nie kontynuować.

#### YubiKey

Dotyczy innego typu klucza sprzętowego, który wyświetla kod na ekranie. Zapoznaj
się z nim i wybierz opcję Anuluj, jeśli zdecydujesz się nie kontynuować.

#### Uwierzytelnianie internetowe

Dotyczy urządzenia sprzętowego z przyciskiem do naciśnięcia. Zapoznaj się z nim
i wybierz opcję Anuluj, jeśli zdecydujesz się nie kontynuować. Pamiętaj, że ta
metoda zostanie pominięta, jeśli użyjesz oddzielnej metody logowania WebAuthn.

#### Kod przez e-mail

W przypadku tej metody kod jest wysyłany na Twój adres e-mail. Zostanie wyświetlony
monit o wprowadzenie tego kodu w celu uzyskania dostępu do witryny. Jest to kod
jednorazowy. Przy każdym logowaniu wysyłany jest nowy kod. Zapoznaj się z nim
i wybierz opcję Anuluj, jeśli zdecydujesz się nie kontynuować.

## Wskazówki

- Nazwa, nazwa logowania i adres e-mail są wymagane.
- Jeśli nie wprowadzono określonego języka, edytora, witryny pomocy i/lub
  strefy czasowej, używane są ustawienia domyślne z konfiguracji globalnej,
  menedżera języków i/lub menedżera szablonów.

*Przetłumaczone przez openai.com*