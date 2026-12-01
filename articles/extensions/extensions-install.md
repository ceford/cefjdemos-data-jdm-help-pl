<!--
{
    "source": "https://docs.joomla.org/Help4.x:Extensions:_Install",
    "title": "Rozszerzenia: instalacja",
    "description": " ",
    "author": ""
}
-->

## Opis

Rozszerzenia służą do dodawania do Joomla! funkcji, które nie występują
w standardowej instalacji. Dostępne są setki rozszerzeń Joomla!,
a kolejne są stale tworzone.

Rozszerzenia dzielą się na pięć typów:

- *Komponent* to miniaplikacja, która renderuje główną część
  strony. Przykładami komponentów są Kontakty, Strona główna i
  Kanały informacyjne.
- *Moduł* to mniejsze rozszerzenie, zwykle używane do renderowania
  niewielkiego elementu wyświetlanego na wielu stronach. Przykładami
  modułów są Menu i Powiązane elementy.
- *Dodatek* to sekcja kodu uruchamiana, gdy w Joomla! wystąpi
  wcześniej zdefiniowane zdarzenie. Na przykład edytory są dodatkami,
  które uruchamiają się po otwarciu sesji edycji.
- Rozszerzenie *językowe* pozwala wyświetlać część front-endową i
  zaplecze Joomla! w dowolnym języku, dla którego istnieje rozszerzenie
  językowe. Dzięki temu Joomla! można wydać w nowym języku bez
  wprowadzania zmian w głównym programie.
- *Szablon* określa sposób wyświetlania zawartości witryny,
  w tym położenie i układ elementów, kolory, czcionki itd. Szablony
  umożliwiają oddzielenie wyglądu witryny od jej zawartości.

### Wspólne elementy

Niektóre elementy tej strony zostały omówione w osobnych artykułach
pomocy:

* [Paski narzędzi](jdocmanual?article=help/common-elements/toolbars).

## Jak uzyskać dostęp

- W menu administratora wybierz **System → Panel instalacji → Rozszerzenia**.

Dostępne są cztery metody instalacji. Jeśli **Instalacja z internetu** została
umieszczona na pierwszym miejscu listy lub była ostatnio wybraną metodą,
wystąpi krótkie opóźnienie, ponieważ Joomla pobiera początkowy wybór danych
rozszerzeń z katalogu rozszerzeń Joomla.

Standardowa kolejność kart dla metod instalacji jest następująca:

* Prześlij plik pakietu
* Instalacja z folderu
* Instalacja z adresu URL
* Instalacja z internetu

Do zainstalowania danego rozszerzenia potrzebna jest tylko jedna metoda.
Standardowa procedura instalowania rozszerzenia Joomla! jest następująca:

1.  Pobierz z witryny dostawcy rozszerzenia do lokalnego katalogu na
    komputerze jeden lub więcej plików archiwów (zwykle w formacie
    „.zip” lub „tar.gz”). Pamiętaj, że niektóre rozszerzenia są
    instalowane jako jeden plik (na przykład jeden komponent lub moduł),
    podczas gdy inne rozszerzenia mogą składać się z dwóch lub większej
    liczby plików (na przykład komponentu i modułu). Jeśli części są
    dwie lub więcej, każda z nich może mieć własny plik archiwum. Części
    mogą też być połączone w pliku pakietu.
2.  Wybierz jedną z opisanych metod, aby zainstalować rozszerzenie.
3.  Po zakończeniu na ekranie zostanie wyświetlony komunikat **Sukces** lub
    **Błąd**.
4.  W zależności od rozszerzenia może być konieczne jego włączenie
    (na przykład na listach modułów lub dodatków).

## Karta Prześlij plik pakietu

![Karta instalacji rozszerzenia — przesyłanie pliku pakietu](../../../pl/images/extensions/extensions-install/01-upload-package-file.png)

- Przeciągnij i upuść plik archiwum rozszerzenia lub przejdź do lokalizacji,
  w której został pobrany.

Przesyłanie rozpocznie się automatycznie. Zwróć uwagę na wartość **Maksymalny
rozmiar przesyłanego pliku: 32.00MB** określoną dla instalacji. Jeśli nie
możesz zwiększyć tej wartości, możesz użyć opcji *Instalacja z folderu*.

## Karta Instalacja z folderu

![Karta instalacji rozszerzenia — instalacja z folderu](../../../pl/images/extensions/extensions-install/02-install-from-folder.png)

1.  Utwórz tymczasowy katalog na lokalnym dysku twardym i wypakuj plik
    archiwum rozszerzenia do tego katalogu.
2.  Korzystając z FTP, prześlij zawartość tego katalogu (w tym pliki
    i podkatalogi) do katalogu na serwerze.
3.  W polu *Katalog instalacji* określ katalog na serwerze, do którego
    przesłano pliki i podkatalogi pakietu.
4.  Kliknij przycisk *Sprawdź i zainstaluj*, a Joomla! zainstaluje
    zawartość wskazanego katalogu.

Należy pamiętać, że powszechną praktyką jest umieszczanie folderu zawierającego
wypakowane rozszerzenie w folderze tmp witryny Joomla.

## Karta Instalacja z adresu URL

![Karta instalacji rozszerzenia — instalacja z adresu URL](../../../pl/images/extensions/extensions-install/03-install-from-url.png)

Zamiast pobierać plik archiwum na komputer lokalny, wystarczy określić
adres URL docelowego pliku archiwum. Następnie kliknij przycisk „Sprawdź i
zainstaluj”, a Joomla! automatycznie zainstaluje plik bezpośrednio z tego
adresu URL. *Pamiętaj, że w przypadku tej metody kopia pliku archiwum nie
zostanie zapisana na komputerze lokalnym.*

## Karta Instalacja z internetu

Aby zainstalować rozszerzenie bezpośrednio z katalogu rozszerzeń Joomla
(JED). Możesz wyświetlić rozszerzenia według kategorii lub wyszukać je,
podając część nazwy.

![Karta instalacji rozszerzenia — instalacja z internetu](../../../pl/images/extensions/extensions-install/04-install-from-web.png)

## Wskazówki

- Dostępne są cztery alternatywne metody instalacji, jak wskazano powyżej.
  Najczęściej stosowana jest metoda „Prześlij plik pakietu”.
- Jeśli chcesz zainstalować moduł lub dodatek innej firmy należący do
  komponentu, zazwyczaj musisz zainstalować również komponent, aby móc
  korzystać z modułu lub dodatku. Jest to zwykle opisane w instrukcji
  instalacji rozszerzenia na stronie internetowej autora.
- Podobnie, jeśli odinstalujesz komponent innej firmy, który ma również
  własne moduły lub dodatki, moduły i dodatki te nie będą już mogły być
  używane. Dlatego zazwyczaj zaleca się również odinstalowanie tych
  zależnych modułów i dodatków.
- Niektóre komponenty opracowane przez zewnętrznych programistów mogą mieć
  własne moduły lub dodatki dołączone do instalatora. W takim przypadku
  upewnij się, że katalogi tych modułów lub dodatków są zapisywalne. W
  przeciwnym razie rozszerzenie nie będzie działać prawidłowo.
- **OSTRZEŻENIE DOTYCZĄCE BEZPIECZEŃSTWA:** Zaleca się używanie w witrynie
  tylko tych rozszerzeń innych firm, których naprawdę potrzebujesz. Nie
  używaj działającej witryny do celów testowych, ponieważ może to narazić
  witrynę i serwer na niebezpieczeństwo. Przed wdrożeniem nowych rozszerzeń
  w działającej witrynie przetestuj je w lokalnej witrynie testowej.
- Nie instaluj rozszerzeń Joomla! pobranych z witryn typu
  [Warez](https://en.wikipedia.org/wiki/Warez), ponieważ
  mogą być zainfekowane wirusem lub złośliwym oprogramowaniem, które
  powoduje uszkodzenia serwera i może zainfekować komputery odwiedzających!
- Instalowanie zdalnego adresu URL może być niebezpieczne. Z tego powodu
  podczas instalowania nowych rozszerzeń zazwyczaj zaleca się korzystanie
  z opcji „Zainstaluj z internetu”, „Prześlij plik pakietu” lub „Zainstaluj
  z katalogu”.

*Przetłumaczone przez openai.com*