<!--
{
    "source": "https://docs.joomla.org/Help4.x:Edit_Associations",
    "title": "Edycja powi\u0105za\u0144",
    "description": " ",
    "author": ""
}
-->

## Cel

W witrynach wielojęzycznych można utworzyć element w jednym języku i
połączyć go z równoważnym elementem w jednym lub kilku innych językach. To
połączenie jest nazywane **powiązaniem**. Należy je utworzyć ręcznie.

Karta Powiązania wykonuje to w formularzu edycji różnych komponentów: artykułu,
kategorii, kontaktu, pozycji menu i kanału informacyjnego.

## Przykład: Artykuły: karta edycji powiązań

![Karta edycji powiązań artykułu](../../../pl/images/common-elements/edit-associations/01-articles-edit-association-tab.png)

Na ilustracji artykuł został utworzony w języku niemieckim. To właśnie ten artykuł
jest edytowany. Lista powiązań pokazuje dostępne języki inne niż niemiecki.
Utworzono powiązanie z tym samym artykułem w języku angielskim. Można je
edytować lub wyczyścić. Powiązania z tym samym artykułem w innych językach
można utworzyć, wybierając artykuł spośród już dostępnych artykułów lub
tworząc nowy artykuł.

Przycisk **Wybierz** otwiera modalne okno dialogowe zawierające listę artykułów
w wybranym języku, z której można dokonać wyboru.

Przycisk **Utwórz** otwiera modalne okno dialogowe zawierające formularz
**Nowy artykuł** z już ustawionym językiem.

Przycisk **Edytuj** otwiera modalne okno dialogowe zawierające formularz
**Edytuj artykuł**.

Przycisk **Rozpropaguj** może być nieco trudny do zrozumienia. Załóżmy, że masz
dwa artykuły o nazwach *Lorem Ipsum (fr-FR)* i *Lorem Ipsum (en-GB)*, które są
już powiązane. Decydujesz się dodać trzeci artykuł i powiązać go z
dwoma już powiązanymi artykułami.

* Wybierz przycisk **Nowy** na pasku narzędzi listy artykułów.
* Wprowadź tytuł i wybierz **Język**. Wartość domyślna *Wszystkie* nie działa w
    przypadku powiązań wielojęzycznych.
* Wybierz kartę **Powiązania**.
* W przypadku **języka**, o którym wiesz, że ma istniejące powiązanie, które
    chcesz powiązać z nowym artykułem:
    * Użyj przycisku **Wybierz**, aby je znaleźć i wybrać. Na przykład
    *Lorem Ipsum (fr-FR)*. Nowo wybrane powiązanie będzie mieć przycisk
    *Rozpropaguj*.
* Wybierz przycisk **Rozpropaguj**.
* Wszystkie inne elementy powiązane z *Lorem Ipsum (fr-FR)* zostaną powiązane z
    nowym elementem; w tym przykładzie zostanie również wybrany *Lorem Ipsum
    (de-DE)* i będzie on mieć przycisk *Rozpropaguj*.
* Wybierz przycisk **Zapisz i zamknij**.

*Przetłumaczone przez openai.com*