<!--
{
    "source": "https://docs.joomla.org/Chunk4x:Extensions_Plugin_Manager_Edit_Authentication_Group",
    "title": "Grupa uwierzytelniania",
    "description": " ",
    "author": ""
}
-->

## Opis grupy

Wtyczki w tej grupie służą do standardowego logowania użytkowników do interfejsów witryny lub administratora. Domyślnie używane jest uwierzytelnianie Joomla. Metoda *Cookie* jest używana w połączeniu z funkcją *Zapamiętaj mnie* wyłącznie podczas logowania do witryny. Plik cookie jest ustawiany po pierwszym zalogowaniu za pomocą jednej z pozostałych metod.

## Uwierzytelnianie — Cookie

![wtyczka uwierzytelniania za pomocą plików cookie](../../../en/images/plugins/plugin-group-authentication/01-authentication-cookie-plugin-tab.png)

- **Czas życia pliku cookie** Liczba dni do wygaśnięcia pliku cookie uwierzytelniania. Inne czynniki mogą spowodować jego wcześniejsze wygaśnięcie. Dłuższy czas jest mniej bezpieczny.
- **Długość klucza** Długość klucza używanego do szyfrowania pliku cookie. Dłuższe klucze są bezpieczniejsze, ale spowalniają działanie.

## Uwierzytelnianie — Joomla

Ta wtyczka obsługuje domyślną metodę uwierzytelniania użytkowników w Joomla. Nie ma żadnych opcji.

## Uwierzytelnianie — LDAP

Ta wtyczka obsługuje uwierzytelnianie użytkowników za pośrednictwem serwera LDAP.

![wtyczka uwierzytelniania LDAP](../../../en/images/plugins/plugin-group-authentication/02-authentication-ldap-plugin-tab.png)

- **Host** Adres URL hosta. Na przykład `openldap.mycompany.org`.
- **Port** Numer portu. Domyślnie jest to 389.
- **LDAP V3** Określa, czy ten host używa protokołu LDAP w wersji 3. Domyślnie używany jest LDAP v2.
- **Negocjuj TLS** Określa, czy z tym hostem ma być używane szyfrowanie TLS. Jeśli ustawiono *Tak*, cały ruch do tego serwera i z niego musi być szyfrowany.
- **Podążaj za odwołaniami** Określa, czy flaga LDAP_OPT_REFERRALS ma mieć wartość Tak czy Nie. W przypadku hostów z systemem Windows 2003 należy ustawić wartość Nie.
- **Metoda autoryzacji** *Bezpośrednie powiązanie jako użytkownik* lub *Powiązanie i wyszukiwanie*.
- **Bazowy DN** Bazowy DN serwera LDAP.
- **Ciąg wyszukiwania** Ciąg zapytania używany do wyszukania określonego użytkownika. Słowo kluczowe `[search]` jest zastępowane loginem wpisanym przez użytkownika. Na przykład: `uid=[search]`. Można wprowadzić więcej niż jeden ciąg wyszukiwania. Należy je rozdzielić średnikiem `;`. Opcja jest używana tylko podczas wyszukiwania.
- **DN użytkownika** Słowo kluczowe `[username]` jest dynamicznie zastępowane nazwą użytkownika wpisaną przez użytkownika. Przykładowy ciąg to: `uid=[username], dc=[my-domain], dc=[com]`. Można wprowadzić więcej niż jeden ciąg. Należy je rozdzielić średnikiem `;`. Opcja jest używana tylko wtedy, gdy powyższa metoda autoryzacji jest ustawiona na *Bezpośrednie powiązanie jako użytkownik*.
- **Nazwa użytkownika połączenia i hasło połączenia** Określają parametry połączenia używane podczas wyszukiwania DN. W przypadku wyszukiwania anonimowego oba pola należy pozostawić puste. W przypadku połączenia administracyjnego *Nazwa użytkownika połączenia* to nazwa użytkownika konta administracyjnego (na przykład *Administrator*). W takim przypadku *Hasło połączenia* to rzeczywiste hasło do tego konta administracyjnego.
- **Mapowanie: pełna nazwa** Atrybut LDAP zawierający pełną nazwę użytkownika.
- **Mapowanie: adres e-mail** Atrybut LDAP zawierający adres e-mail użytkownika.
- **Mapowanie: identyfikator użytkownika** Atrybut LDAP zawierający identyfikator logowania użytkownika. W przypadku usługi Active Directory jest to `sAMAccountName`.
- **Debugowanie** Włącza debugowanie na stałe na poziomie 7.

*Przetłumaczone przez openai.com*