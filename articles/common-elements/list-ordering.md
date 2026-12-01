<!--
{
    "source": "https://docs.joomla.org/Help6.x:List_Ordering",
    "title": "Kolejno\u015b\u0107 element\u00f3w",
    "description": " ",
    "author": ""
}
-->

## Kiedy kolejność ma znaczenie

Kolejność elementów na liście zaczyna mieć znaczenie podczas wyświetlania jej
w interfejsie witryny. Załóżmy na przykład, że masz kilka wyróżnionych artykułów,
które prezentujesz w układzie Wyróżniony artykuł. Formularz danych pozycji menu dla tego
układu oferuje kilka alternatyw *Kolejności artykułów*, z których jedną jest
**Kolejność wyróżnionych artykułów**. Domyślna kolejność jest zgodna z kolejnością,
w jakiej artykuły zostały dodane. Co jednak zrobić, jeśli chcesz, aby jeden konkretny
artykuł znalazł się na początku listy? Jeśli masz komitet z artykułami dotyczącymi
każdego członka, możesz chcieć, aby przewodniczący znajdował się na pierwszej pozycji
w układzie strony głównej.

Ta sama zasada dotyczy układów Blog kategorii. Możesz mieć kilka komitetów,
każdy w innej kategorii. W takim przypadku filtrujesz listę artykułów według kategorii
i umieszczasz artykuł dotyczący przewodniczącego na początku listy.

## Kolumna kolejności

W widoku listy komponentu kolumna kolejności znajduje się zwykle jako druga od lewej
(w językach pisanych od lewej do prawej), bezpośrednio obok kolumny pól wyboru. Jeśli
lista nie jest posortowana według kolumny kolejności, będzie ona pusta. W takim
przypadku należy wybrać ikonę kolumny kolejności, podwójny chevron
(<span class="ms-1 icon-sort"></span>). Każde wybranie ikony przełącza kolejność
rosnącą na malejącą i odwrotnie. Aby przeciągnąć element w górę, w kierunku początku
listy, należy ustawić kolejność rosnącą
(<span class="ms-1 icon-caret-up"></span>). Jest to wskazane w polu kolejności
sortowania na pasku wyszukiwania.

## Przeciąganie i upuszczanie

Po ustawieniu kolumny kolejności do użycia każdy element będzie zawierał ikonę pionowego
wielokropka (<span class="icon-ellipsis-v"></span>). Tę ikonę można
przeciągać w górę lub w dół, aby zmienić kolejność na liście. Nowa kolejność listy jest
ustawiana w bazie danych za pomocą wywołania JavaScript. Strona nie jest przeładowywana.

To wymaga wprawy! Trzeba poćwiczyć. Jest to również jedna z sytuacji, w których
możesz chcieć ustawić limit listy na *Wszystko*.

*Przetłumaczone przez openai.com*