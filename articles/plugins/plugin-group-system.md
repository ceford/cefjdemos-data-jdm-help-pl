<!--
{
    "source": "https://docs.joomla.org/Chunk4x:Extensions_Plugin_Manager_Edit_System_Group",
    "title": "Grupa systemowa",
    "description": " ",
    "author": ""
}
-->

## Opis grupy

### System - Dodatkowe funkcje ułatwień dostępu

Ten dodatek dodaje do witryny pasek narzędzi ułatwień dostępu z dodatkowymi opcjami dostępności.

![Formularz dodatkowych funkcji ułatwień dostępu systemu](../../../en/images/plugins/plugin-group-system/01-additional-accessibility-features.png)

### System - Debugowanie

Ten dodatek udostępnia informacje debugowania. Raport jest wyświetlany poniżej głównego ekranu interfejsu strony i zaplecza instalacji Joomla!

#### Karta dodatku

![Karta dodatku formularza debugowania systemu](../../../en/images/plugins/plugin-group-system/02-debug-plugin-tab.png)

- **Dozwolone grupy** Grupy użytkowników, które po włączeniu zobaczą informacje debugowania.
- **Pokaż profilowanie** Określa, czy wyświetlać informacje o punktach kontrolnych profilowania.
- **Pokaż zapytania** Określa, czy uwzględniać dziennik zapytań SQL w informacjach debugowania.
- **Pokaż użycie pamięci** Określa, czy uwzględniać dane dotyczące użycia pamięci w informacjach debugowania.

#### Karta języka

![Karta języka formularza debugowania systemu](../../../en/images/plugins/plugin-group-system/03-debug-language-tab.png)

- **Pokaż błędy podczas analizowania plików językowych** Określa, czy wyświetlać listę plików językowych zawierających błędy wynikające z ich niezgodności ze specyfikacją plików językowych Joomla!
- **Pokaż pliki językowe** Określa, czy wyświetlać pliki językowe załadowane w celu wygenerowania strony.
- **Pokaż ciąg językowy** Określa, czy uwzględniać niezdefiniowane ciągi językowe w informacjach debugowania.
- **Usuń pierwsze słowo** Określa, czy zawsze usuwać pierwsze słowo z ciągów wielowyrazowych.
- **Usuń z początku** Usuwa określone słowa z początku ciągu językowego. W przypadku wielu słów oddziel każde słowo znakiem pionowej kreski ( | ), na przykład: word1|word2
- **Usuń z końca** Usuwa określone słowa z końca ciągu językowego. W przypadku wielu słów oddziel każde słowo znakiem pionowej kreski ( | ), na przykład: word1|word2

#### Karta rejestrowania

![Karta rejestrowania formularza debugowania systemu](../../../en/images/plugins/plugin-group-system/04-debug-logging-tab.png)

### System - Pola

Dodatek pól systemowych wymagany do wyświetlania pól niestandardowych.

### System - Nagłówki HTTP

Ten dodatek może ustawiać nagłówki HTTP związane z bezpieczeństwem. Więcej informacji na temat tego dodatku można znaleźć w dokumentacji zarządzania nagłówkami HTTP.

![Formularz nagłówków HTTP systemu](../../../en/images/plugins/plugin-group-system/05-http-headers.png)

### System - Wyróżnianie

Dodatek systemowy do wyróżniania określonych terminów.

### System - Harmonogram zadań

Ten dodatek wyszukuje zadania dodatków zadań do uruchomienia.

![Formularz harmonogramu zadań systemu](../../../en/images/plugins/plugin-group-system/06-job-scheduler.png)

- **Częstotliwość (w minutach)** Ustaw zero, aby uruchamiać przy każdym wczytaniu strony (do testowania).
- **Webcron** Ustaw Tak, aby wywoływać jako polecenie CLI. Więcej informacji można znaleźć w artykule Pisanie aplikacji CLI.
- **Klucz aktywacji** Klucz przekazywany w poleceniu Webcron.

### System - Statystyki Joomla!

![Formularz statystyk Joomla](../../../en/images/plugins/plugin-group-system/07-joomla-statistics.png)

- **Unikatowy identyfikator** Identyfikator umożliwiający projektowi Joomla! zliczanie unikatowych instalacji dodatku. Jest on wysyłany na serwer wraz ze statystykami.
- **Interwał (w godzinach)** Statystyki będą wysyłane co X godzin. Wartość domyślna to 12.
- **Tryb** Wybierz sposób wysyłania statystyk.

### System - Powiadomienie o aktualizacji Joomla!

![Formularz powiadomienia o aktualizacji Joomla](../../../en/images/plugins/plugin-group-system/08-joomla-update-notification.png)

- **Adresy e-mail superużytkowników** Oddzielona przecinkami lista adresów e-mail, na które będą wysyłane wiadomości e-mail z powiadomieniami o aktualizacjach. Adresy na liście MUSZĄ należeć do istniejących użytkowników witryny, którzy mają uprawnienia superużytkownika. Jeśli żaden z wymienionych adresów e-mail nie należy do superużytkownika lub pole pozostanie puste, wiadomość e-mail z powiadomieniem o aktualizacji otrzymają wszyscy superużytkownicy tej witryny.
- **Język wiadomości e-mail** Jeśli wybierzesz opcję Automatycznie (domyślnie), wiadomość e-mail z powiadomieniem o aktualizacji wysłana do superużytkowników będzie w języku witryny obowiązującym w chwili wywołania dodatku. Wybierając tutaj język, wymuszasz wysyłanie wiadomości e-mail z powiadomieniami o aktualizacjach w tym konkretnym języku.

### System - Kod języka

Umożliwia zmianę kodu języka w wygenerowanym dokumencie HTML w celu poprawy SEO. Pola pojawią się po włączeniu i zapisaniu dodatku. Więcej informacji można znaleźć na stronie W3.org.

### System - Filtr języka

![Formularz filtra języka systemu](../../../en/images/plugins/plugin-group-system/09-language-filter.png)

- **Wybór języka dla nowych odwiedzających** Określa, czy wybrać domyślny język witryny, czy automatycznie wykrywać ustawienia przeglądarki.
- **Automatyczna zmiana języka** Ta opcja automatycznie zmieni język treści używany w witrynie, gdy użytkownik zmieni język witryny.
- **Powiązania** Umożliwia powiązanie elementów podczas przełączania z jednego języka na inny.
- **Dodaj alternatywne znaczniki meta** Dodaje alternatywne znaczniki meta dla pozycji menu z powiązanymi pozycjami menu w innych językach.
- **Dodaj znacznik meta x-default** Dodaje znacznik meta x-default w celu poprawy SEO.
- **Język x-default** Wybierz język x-default.
- **Usuń kod języka z adresu URL** Określa, czy usunąć zdefiniowany kod języka z adresu URL (np. your_domain_name/en) języka treści odpowiadającego domyślnemu językowi witryny, gdy adresy SEF są ustawione na *Tak*.
- **Czas życia pliku cookie** Pliki cookie języka można ustawić tak, aby wygasały po zakończeniu *Sesji* lub po upływie *Roku*.

### System - Rotacja dzienników

![Formularz rotacji dzienników systemu](../../../en/images/plugins/plugin-group-system/10-log-rotation.png)

- **Rotacja dzienników (w dniach)** Jak często dzienniki powinny być poddawane rotacji.
- **Maksymalna liczba dzienników** Maksymalna liczba starych dzienników, które należy zachować.

### System - Wylogowanie

Wtyczka wylogowania systemu umożliwia przekierowanie użytkownika przez Joomla na stronę główną, jeśli zdecyduje się on wylogować, będąc na stronie z ograniczonym dostępem.

### System - Pamięć podręczna stron

Ta wtyczka umożliwia buforowanie stron. Buforowanie stron pozwala serwerowi internetowemu zapisywać migawki stron i używać ich podczas udostępniania stron internetowych. Zwiększa to wydajność witryny i zmniejsza obciążenie serwera. Ta wtyczka ma następujące opcje:

![Formularz pamięci podręcznej stron systemu](../../../en/images/plugins/plugin-group-system/11-page-cache.png)

- **Używaj pamięci podręcznej przeglądarki** Określa, czy używać mechanizmu przechowywania pamięci podręcznej strony w lokalnej przeglądarce. Domyślnie ustawiona jest opcja *Nie*.
- **Wyklucz pozycje menu** Wybierz pozycje menu, które chcesz wykluczyć z buforowania.

### System - Zgoda na prywatność

Ta wtyczka umożliwia zbieranie zgód użytkowników na politykę prywatności witryny oraz zarządzanie okresem ważności zgody.

![Formularz zgody na prywatność systemu](../../../en/images/plugins/plugin-group-system/12-privacy-consent.png)

- **Skrócona polityka prywatności** Umożliwia wprowadzenie podsumowania polityki prywatności lub zachowanie istniejącego tekstu.
- **Typ polityki prywatności** Wybierz między artykułem a pozycją menu. W zależności od wyboru zostanie wyświetlone jedno z dwóch poniższych pól.
- **Artykuł dotyczący prywatności** Wybierz lub utwórz artykuł dotyczący polityki prywatności, do którego ma prowadzić formularz użytkownika.
- **Pozycja menu dotycząca prywatności** Wybierz lub utwórz pozycję menu powiązaną z artykułem zawierającym politykę prywatności.
    - *Uwaga:* Zachowaj szczególną ostrożność w przypadku witryn wielojęzycznych. Najlepiej upewnić się, że artykuł lub pozycja menu występuje jako powiązanie we wszystkich językach.
- **Komunikat przekierowania** Komunikat, który zostanie wyświetlony podczas przekierowania. Wprowadź własny komunikat lub zachowaj istniejący.

![Karta wygaśnięcia zgody na prywatność systemu](../../../en/images/plugins/plugin-group-system/13-consent-expiration.png)

- **Włącz** (Tak/Nie) Wygaśnięcie jest domyślnie wyłączone. Włącz tę opcję, jeśli chcesz sprawdzać wygaśnięcie zgód na prywatność.
- **Okresowe sprawdzanie (dni)** (od 0 do 120 dni) Domyślnie 30 dni. Jeśli wygaśnięcie jest włączone, określ liczbę dni, po których ma być wykonywane sprawdzanie.
- **Wygaśnięcie** (od 180 do 720 dni) Domyślnie 360 dni. Jeśli wygaśnięcie jest włączone, określ liczbę dni, po których zgoda na prywatność wygaśnie.
- **Przypomnienie** (od 0 do 120 dni) Domyślnie 30 dni. Jeśli wygaśnięcie jest włączone, określ liczbę dni przed wygaśnięciem zgody na prywatność, po których ma zostać wysłane przypomnienie.

### System - Przekierowanie

![Formularz przekierowania systemu](../../../en/images/plugins/plugin-group-system/14-redirect.png)

- **Zbieraj adresy URL** Ta opcja steruje zbieraniem adresów URL. Jest to przydatne, aby uniknąć niepotrzebnego obciążenia bazy danych.
- **Uwzględniaj nazwę domeny w wygasłych adresach URL** Zapisuje wygasły adres URL jako bezwzględny (z domeną) lub względny (bez domeny).
- **Wyklucz adresy URL** Zdefiniuj wyrażenia regularne lub terminy, które powinny być wykluczone z zapisywania.

### System - Zapamiętaj mnie

Ta wtyczka zapewnia funkcję *Zapamiętaj mnie*. Umożliwia witrynie *zapamiętanie* nazwy użytkownika i hasła, dzięki czemu po powrocie do witryny użytkownik może zostać automatycznie zalogowany. Ta wtyczka nie ma żadnych opcji.

### System - SEF

Ta wtyczka dodaje obsługę SEF do odnośników w dokumencie. Działa bezpośrednio na kodzie HTML i nie wymaga specjalnego znacznika. Ma następujące opcje:

![Formularz SEF systemu](../../../en/images/plugins/plugin-group-system/15-sef.png)

- **Domena witryny** Jeśli witryna jest dostępna za pośrednictwem więcej niż jednej domeny, wprowadź tutaj preferowaną domenę (czasami określaną jako kanoniczna). Uwaga: https://example.com i https://www.example.com to różne domeny.

### System — Czyszczenie danych sesji

![Formularz czyszczenia danych sesji systemu](../../../en/images/plugins/plugin-group-system/16-session-data-purge.png)

- **Włącz czyszczenie danych sesji** Po włączeniu ta wtyczka będzie próbowała usuwać wygasłe dane z częstotliwością obliczoną na podstawie prawdopodobieństwa i dzielnika.
- **Włącz czyszczenie metadanych sesji** Po włączeniu ta wtyczka będzie usuwać opcjonalne metadane sesji z bazy danych. Należy pamiętać, że ta operacja nie zostanie wykonana, gdy używany jest moduł obsługi bazy danych, ponieważ dane te są usuwane w ramach operacji czyszczenia danych sesji.
- **Prawdopodobieństwo** W połączeniu z polem dzielnika te dwa pola służą do określania częstotliwości uruchamiania operacji czyszczenia danych sesji podczas żądania.
- **Dzielnik** W połączeniu z polem prawdopodobieństwa te dwa pola służą do określania częstotliwości uruchamiania operacji czyszczenia danych sesji podczas żądania. Prawdopodobieństwo jest obliczane jako prawdopodobieństwo/dzielnik, np. 1/100 oznacza 1% szans na uruchomienie procesu przy każdym żądaniu.

### System — Przejdź do nawigacji

Wtyczka tworzy rozwijane menu zawierające odnośniki do ważnych miejsc na danej stronie internetowej. Ułatwia to użytkownikom klawiatur i czytników ekranu szybkie przechodzenie do wybranej lokalizacji poprzez wybranie jej z listy opcji.

![Formularz systemowej funkcji przejścia do nawigacji](../../../en/images/plugins/plugin-group-system/17-skip-to-navigation.png)

### System — Dziennik działań użytkowników

![Formularz systemowego dziennika działań użytkowników](../../../en/images/plugins/plugin-group-system/18-user-actions-log.png)

- **Liczba dni do usunięcia dzienników** Wprowadź, przez ile dni dzienniki powinny być przechowywane, zanim zostaną usunięte. Wprowadź 0, jeśli nie chcesz usuwać dzienników.

### System — Dziennik użytkownika

![Formularz systemowego dziennika użytkownika](../../../en/images/plugins/plugin-group-system/19-user-log.png)

- **Rejestruj nazwy użytkowników** Ta opcja będzie rejestrować nazwę użytkownika używaną podczas nieudanej próby uwierzytelnienia.

*Przetłumaczone przez openai.com*