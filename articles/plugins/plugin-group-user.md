<!--
{
    "source": "https://docs.joomla.org/Chunk4x:Extensions_Plugin_Manager_Edit_User_Group",
    "title": "Grupa u\u017cytkownik\u00f3w",
    "description": " ",
    "author": ""
}
-->

## Opis grupy

### Użytkownik — Twórca kontaktu

![Formularz twórcy kontaktu użytkownika](../../../en/images/plugins/plugin-group-user/01-contact-creator.png)

- **Automatyczna strona internetowa** Sformatowany ciąg znaków służący do automatycznego generowania strony internetowej kontaktu. [name] jest zastępowane nazwą, [username] nazwą użytkownika, [userid] identyfikatorem użytkownika, a [email] adresem e-mail.
- **Kategoria** Kategoria, do której kontakty są domyślnie przypisywane.
- **Automatycznie opublikuj kontakt** Opcjonalnie ustaw automatycznie utworzony kontakt jako opublikowany i widoczny dla odwiedzających witrynę.

### Użytkownik — Token API Joomla

Umożliwia zarządzanie tokenami bezpieczeństwa używanymi do uwierzytelniania w aplikacji Joomla API (zdalny dostęp do witryny). Tokeny te są ściśle osobiste. Możesz wyświetlić własny token, ale możesz tylko wyłączyć lub zresetować tokeny innych użytkowników.

![Formularz tokenu API Joomla użytkownika](../../../en/images/plugins/plugin-group-user/02-joomla-api-token.png)

- **Dozwolone grupy użytkowników** Wybierz co najmniej jedną grupę, aby umożliwić jej używanie tokenów Joomla do uwierzytelniania w aplikacji Joomla API.

### Użytkownik — Joomla!

![Formularz użytkownika Joomla](../../../en/images/plugins/plugin-group-user/03-joomla.png)

- **Automatycznie twórz użytkowników** Określa, czy automatycznie tworzyć zarejestrowanych użytkowników Joomla!, jeśli jest to możliwe. Wartość domyślna to *Tak*.
- **Wiadomość e-mail z powiadomieniem do użytkownika** Gdy administrator tworzy konto użytkownika, określa, czy do użytkownika zostanie wysłana wiadomość e-mail zawierająca jego nazwę użytkownika i hasło.
- **Wymuś wylogowanie ze wszystkich sesji?** Ustaw wartość Nie, aby to wyłączyć.

### Użytkownik — Profil

Ten dodatek umożliwia korzystanie z profili użytkowników w witrynie. Użytkownicy witryny będą mogli wypełniać pola profilu włączone w sekcji opcji tego dodatku. Umożliwia kontrolowanie, które pola profilu są wyświetlane w formularzu rejestracji nowego użytkownika i/lub na ekranie edytowalnego profilu każdego użytkownika. Aby określić, które pola są wyświetlane w formularzu rejestracji nowego użytkownika, ustaw opcje pól w sekcji o nazwie Informacje o profilu użytkownika wymagane podczas rejestracji. W przypadku pól profilu wyświetlanych na ekranie profilu użytkownika, które można edytować po zalogowaniu, ustaw opcję pola w sekcji opcji o nazwie Wymagane informacje o profilu użytkownika. Każde pole ma następujące opcje:

- **Wymagane** Pole jest widoczne w profilach użytkowników, a użytkownicy muszą je wypełnić.
- **Opcjonalne** Pole jest widoczne w profilach użytkowników, ale jest opcjonalne i użytkownicy nie muszą go wypełniać.
- **Wyłączone** Pole jest wyłączone i niewidoczne w profilach użytkowników.

![Formularz profilu użytkownika](../../../en/images/plugins/plugin-group-user/04-profile.png)

- **Wszystkie pola** Dostępne są trzy opcje, z wyjątkiem pola Warunki korzystania z usługi, które oferuje wybór między *Wymagane* a *Wyłączone*.

### Użytkownik — Warunki korzystania

Ten dodatek umożliwia zbieranie zgód użytkowników na warunki korzystania z witryny.

![Formularz warunków korzystania użytkownika](../../../en/images/plugins/plugin-group-user/05-terms-and-conditions.png)

- **Skrócone warunki korzystania** Umożliwia wprowadzenie podsumowania warunków korzystania lub użycie domyślnego języka.
- **Artykuł z warunkami korzystania** Wybierz artykuł dotyczący warunków korzystania lub utwórz go, aby umieścić do niego odsyłacz w formularzu użytkownika.
*Przetłumaczone przez openai.com*