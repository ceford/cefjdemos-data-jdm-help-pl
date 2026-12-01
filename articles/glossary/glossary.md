<!--
{
    "source": "https://docs.joomla.org/Help4.x:Glossary",
    "title": "S\u0142ownik: Wprowadzenie",
    "description": " ",
    "author": ""
}
-->

Słownik Joomla! jest pomocny w wyjaśnianiu typowych terminów używanych
w samouczkach Joomla!, ekranach pomocy i zaawansowanej dokumentacji.

## Lista kontroli dostępu

## Alias

## Kotwica

Kotwica jest tworzona za pomocą znacznika `<a>` w języku HTML. Kotwica umożliwia
umieszczenie zakładki wewnątrz strony HTML. W Joomla! można umieścić
kotwicę wewnątrz artykułu (na przykład za pomocą edytora TinyMCE). Umożliwia to
utworzenie odnośnika, który prowadzi bezpośrednio do tego miejsca w artykule.

Kod źródłowy HTML kotwicy wygląda następująco:

    <a name="my_anchor" title="My Anchor"></a>

Do kotwicy z tej samej strony można odwołać się za pomocą kodu HTML

    <a href="#my_anchor" ></a>

Kliknięcie tego odnośnika przeniesie bezpośrednio do miejsca znacznika kotwicy.

Do kotwicy na innej stronie można odwołać się, dodając „#” oraz
nazwę kotwicy na końcu adresu URL. W powyższym przykładzie, jeśli adres URL
artykułu to `http://www.mysite.com/my_article.html`, można
utworzyć bezpośredni odnośnik do kotwicy na tej stronie za pomocą adresu URL
`http://www.mysite.com/my_article.html#my_anchor`.

## Artykuł

## Kaskadowy arkusz stylów (CSS)

Kaskadowy arkusz stylów, czyli CSS, służy do kontrolowania wyglądu
strony XHTML. Na przykład plik CSS często kontroluje czcionkę,
marginesy, kolor, grafiki tła i inne aspekty wyglądu strony internetowej.
CSS umożliwia oddzielenie zawartości strony XHTML od
jej wyglądu. W Joomla! pliki CSS (na przykład template.css) są
zwykle częścią szablonu.

**Zobacz także:** Szablon, Przyrostek klasy strony, Przyrostek klasy modułu

## Kategoria

Każda część witryny internetowej opartej na Joomla! lub witryny internetowej
dowolnego typu CMS wymaga metody logicznego wyświetlania i przechowywania
zawartości. Zwykle stosuje się do tego kategorie i podkategorie. Joomla! umożliwia
wiele sposobów wyświetlania i używania zawartości kontrolowanej za pomocą
kategoryzacji. Niektóre typy zawartości, które można kategoryzować, to
artykuły (główna zawartość stron internetowych), banery i kontakty.

Kategoria o nazwie *Nieskategoryzowane* jest domyślną kategorią przypisywaną do większości 
typów zawartości. Kategoria *Nieskategoryzowane* nie jest opisowa i powinna być 
używana w razie potrzeby dla typów zawartości, które nie należą do konkretnej 
kategorii.

Podczas tworzenia i przypisywania kategorii należy zaplanować ich strukturę. 
Przykładowo, jest to jeden ze sposobów kategoryzowania kilku artykułów o ptakach: 

- Utwórz dwie kategorie artykułów najwyższego poziomu o nazwach *Zwierzęta* i *Rośliny*.
- W kategorii *Zwierzęta* utwórz podkategorie o nazwach *Ptaki* i 
  *Ssaki*. 
- W podkategorii *Ptaki utwórz kategorie o nazwach *Jastrzębie*, *Papugi* 
  i *Wróble*. Oto wynikowa struktura kategorii

```
- Animals
  - Birds
    - Hawks
    - Parrots
    - Sparrows
  - Mammals
```

Teraz można utworzyć wiele artykułów w podkategoriach Jastrzębie, Papugi i Wróble,
używając różnych nazw rodzajowych lub zwyczajowych określonych
typów tych ptaków.

## Elementy interfejsu

Widoczne elementy interfejsu graficznego aplikacji są czasami
określane jako *elementy interfejsu*.

## Komponent

## Rdzeń

Słowo *rdzeń* w Joomla! odnosi się do rozproszonych plików, które są
potrzebne do utworzenia i administrowania witryną internetową opartą na
Joomla CMS. Rdzeń Joomla zawiera wszystkie niezbędne funkcje do szybkiego
i łatwego tworzenia witryny oraz zarządzania nią. 

## Prefiks tabel bazy danych

Prefiks tabel bazy danych to ciąg znaków (o długości kilku znaków) dodawany
przed nazwą tabel Joomla!. Użycie prefiksu umożliwia uruchamianie wielu 
instalacji Joomla! przy użyciu jednej bazy danych.

Prefiks tabel bazy danych można ustawić podczas instalacji. Późniejsza zmiana
jest możliwa, ale wymaga dostępu do bazy danych za pośrednictwem
narzędzia niezwiązanego z Joomla! lub rozszerzenia Joomla!, takiego jak Akeeba Admin Tools,
i spowoduje pewien czas niedostępności.

Deweloperzy rozszerzeń muszą używać ciągu `#__` do reprezentowania prefiksu.
Zostanie on zastąpiony rzeczywistym prefiksem w czasie działania.

## Rozszerzenie

## LDAP

## Język

Języki są być może najbardziej podstawowym i najważniejszym typem rozszerzeń. Języki 
są dostarczane jako pakiet językowy rdzenia albo pakiet językowy rozszerzenia. 
Pakiety te składają się z plików INI zawierających pary klucz/wartość, które zapewniają 
tłumaczenie statycznych ciągów tekstowych w kodzie źródłowym Joomla!. Umożliwia to 
umiędzynarodowienie zarówno rdzenia Joomla!, jak i komponentów oraz modułów firm 
zewnętrznych. Pakiety językowe rdzenia zawierają również plik meta XML 
opisujący język i dostarczający informacji o czcionkach używanych do 
generowania zawartości PDF.

## Menu

W Joomla! **menu** to moduł zawierający zestaw **pozycji menu** używanych do 
nawigacji. Każda pozycja menu definiuje adres URL strony w witrynie. Zawiera 
ustawienia kontrolujące wyświetlanie zawartości i styl strony.

## Model-View-Controller

Joomla w szerokim zakresie wykorzystuje wzorzec projektowy
<a href="http://en.wikipedia.org/wiki/Model-view-controller"
class="external text" target="_blank"
rel="nofollow noreferrer noopener">Model-View-Controller</a>.

Gdy Joomla rozpoczyna przetwarzanie żądania od użytkownika, takiego jak
żądanie GET dotyczące określonej strony lub żądanie POST zawierające dane
formularza, jedną z pierwszych czynności wykonywanych przez Joomla jest
analiza adresu URL w celu ustalenia, który komponent będzie odpowiedzialny
za przetworzenie żądania, a następnie przekazanie kontroli temu
komponentowi.

Jeśli komponent został zaprojektowany zgodnie ze wzorcem MVC, przekaże
kontrolę kontrolerowi. Kontroler jest odpowiedzialny za analizę żądania i
ustalenie, które modele będą potrzebne do jego spełnienia oraz który widok
należy wykorzystać do zwrócenia wyników użytkownikowi.

Model hermetyzuje dane używane przez komponent. W większości przypadków
dane te będą pochodzić z bazy danych — bazy Joomla lub zewnętrznej bazy
danych — ale model może również pobierać dane z innych źródeł, takich jak
interfejs API usług internetowych działający na innym serwerze. Model jest
także odpowiedzialny za aktualizowanie bazy danych, gdy jest to właściwe.
Celem modelu jest odizolowanie kontrolera i widoku od szczegółów dotyczących
sposobu pobierania lub modyfikowania danych.

Widok jest odpowiedzialny za generowanie danych wyjściowych wysyłanych do
przeglądarki przez komponent. Widok pobiera z modelu wszystkie potrzebne
informacje i odpowiednio je formatuje. Na przykład lista elementów danych
pobranych z modelu może zostać opakowana przez widok w tabelę HTML.

Ponieważ Joomla została zaprojektowana jako system wysoce modułowy, dane
wyjściowe komponentu są zazwyczaj tylko częścią kompletnej strony
internetowej, którą użytkownik ostatecznie zobaczy. Gdy widok wygeneruje
dane wyjściowe, komponent przekazuje kontrolę z powrotem do platformy
Joomla, która następnie ładuje i wykonuje szablon. Szablon łączy dane
wyjściowe komponentu oraz wszystkich modułów aktywnych na bieżącej stronie,
dzięki czemu mogą one zostać dostarczone do przeglądarki jako jedna strona.

Aby zapewnić projektantom stron internetowych dodatkową moc i elastyczność,
którzy mogą być zainteresowani wyłącznie tworzeniem nowych projektów, a nie
modyfikowaniem kodu bazowego, Joomla dzieli tradycyjny widok na oddzielny
widok i układ. Widok pobiera dane z modelu, podobnie jak w tradycyjnym
wzorcu MVC, ale następnie jedynie udostępnia te dane układowi, który jest
odpowiedzialny za ich formatowanie i prezentację użytkownikowi. Zaletą tego
podziału jest to, że system szablonów Joomla zapewnia prosty mechanizm
zastępowania układów w szablonie. Te zastąpienia układów (często nazywane
„zastąpieniami szablonu”, ponieważ stanowią część szablonu, choć w
rzeczywistości zastępowany jest układ) są dołączane do szablonu i zapewniają
projektantowi szablonu pełną kontrolę nad wszystkimi danymi wyjściowymi
rdzenia Joomla oraz zainstalowanych rozszerzeń innych firm zgodnych ze
wzorcem projektowym MVC.

## Moduł

## Sufiks klasy modułu

Sufiks klasy modułu to parametr używany w modułach do dodania nowej klasy CSS
do modułu. Jest używany w połączeniu ze stylami zdefiniowanymi w pliku
user.css w celu zmiany standardowego wyglądu modułu.

Nowa nazwa klasy może służyć do dodania dowolnego pożądanego stylu do modułu
bez konieczności ponownego tworzenia całego istniejącego kodu CSS. Należy
pamiętać, że jeśli tworzysz nową nazwę klasy, powinna ona mieć unikatową
nazwę i nie kolidować z żadnymi istniejącymi nazwami klas.

## Pozycja modułu

## Chrome modułu

## PHP

PHP to komputerowy język skryptowy przeznaczony do tworzenia dynamicznych
stron internetowych. PHP jest szeroko stosowany do tworzenia stron
internetowych i może być osadzany w kodzie HTML. Zazwyczaj działa na
serwerze internetowym, przyjmując kod PHP jako dane wejściowe i tworząc
strony internetowe jako dane wyjściowe. Joomla! jest napisana przede
wszystkim w języku PHP.

## Sufiks klasy strony

Sufiks klasy strony to parametr używany w elementach menu zawierających
treść do dodania nowej klasy CSS do układu strony. Jest używany w połączeniu
ze stylami zdefiniowanymi w pliku user.css w celu zmiany standardowego
wyglądu modułu.

Nowa nazwa klasy może służyć do dodania dowolnego pożądanego stylu do strony
bez konieczności ponownego tworzenia całego istniejącego kodu CSS. Należy
pamiętać, że jeśli tworzysz nową nazwę klasy, powinna ona mieć unikatową
nazwę i nie kolidować z żadnymi istniejącymi nazwami klas.

## Łatka

## Wtyczka

## Adresy URL przyjazne wyszukiwarkom

Adresy URL przyjazne wyszukiwarkom to termin często skracany do SEF URLs
lub w skrócie SEF. Zwykłe adresy URL Joomla! wyglądają mniej więcej tak:

    http://www.yoursite.org/index.php?option=com_content&view=section&id=3&Itemid=41

Opcjonalnie można wyświetlać adresy URL tak, aby wyglądały jak statyczne
strony HTML:

    http://www.yoursite.org/faq.html

Wbudowane opcje umożliwiają generowanie adresów URL SEF. Są one włączane w
*Ustawieniach SEO* (optymalizacji dla wyszukiwarek) na karcie Witryna strony
Konfiguracja globalna. Dostępne są również rozszerzenia innych firm, które
tworzą adresy URL SEF dla Joomla!.

## Rozdzielone menu

Rozdzielone menu to sytuacja, w której różne poziomy pojedynczego menu są
wyświetlane w dwóch lub większej liczbie miejsc na jednej stronie
internetowej.

Na przykład często wymagane jest, aby menu elementów najwyższego poziomu
pojawiało się u góry strony. Po kliknięciu jednego z elementów użytkownik
zostaje przeniesiony na stronę, na której menu drugorzędne, na przykład po
lewej stronie, wyświetla elementy drugiego poziomu należące do zakresu
elementu najwyższego poziomu.

Menu pojawiają się w oddzielnych miejscach na stronie, ale są ze sobą
powiązane, ponieważ jedno wyświetla tylko elementy najwyższego poziomu, a
drugie elementy drugiego poziomu. Koncepcję tę można rozszerzyć o menu dla
elementów trzeciego poziomu i kolejnych.

Można to zrealizować w Joomla, używając pojedynczego menu wielopoziomowego, a
następnie tworząc więcej niż jeden moduł menu, z których każdy odwołuje się
do innego poziomu.

## Szablon

Szablon to rodzaj rozszerzenia Joomla!, który kontroluje wygląd strony.
- Szablon witryny kontroluje publiczny wygląd treści witryny.
- Szablon administratora kontroluje wygląd witryny w zakresie zadań
  administracyjnych, takich jak zarządzanie użytkownikami, menu, artykułami,
  kategoriami, modułami, komponentami, dodatkami i szablonami.

## Styl szablonu

## Pakiet aktualizacyjny

Pakiet aktualizacyjny w Joomla! to pakiet plików zawierający pliki, które
zmieniły się między wersjami Joomla!. Po rozpakowaniu tego archiwum zastępuje
on starą wersję zmodyfikowanych plików nową wersją. Na przykład, jeśli
między wersjami 5.1 i 5.2 zmieniono pięćdziesiąt plików, pakiet aktualizacyjny
zawierałby te pięćdziesiąt plików oraz instrukcje dotyczące przeprowadzenia
aktualizacji. Czasami obejmuje to aktualizacje bazy danych i usunięcie plików,
które nie są już używane.

*Przetłumaczone przez openai.com*