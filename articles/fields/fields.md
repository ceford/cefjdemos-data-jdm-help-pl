<!--
{
    "source": "https://docs.joomla.org/Help4.x:Component:_Fields",
    "title": "Komponent: Pola",
    "description": " ",
    "author": ""
}
-->

## Opis

Pola służą do wyświetlania dodatkowych atrybutów artykułów, kontaktów lub użytkowników.
Dane są wprowadzane w formularzu edycji w panelu administratora i wyświetlane w witrynie.
Przykład:

Załóżmy, że piszesz artykuły o aspektach przyrody, czasami o kwiatach, a czasami
o zwierzętach. Jednym z pól, które możesz chcieć zapisywać i wyświetlać dla obu
kategorii, jest nazwa łacińska, co wymaga pola tekstowego. Innym może być siedlisko:
las, staw, łąka itd., co wymaga listy rozwijanej. W przypadku kwiatów możesz chcieć
zapisywać porę kwitnienia za pomocą 4 pól wyboru, po jednym dla każdej pory roku,
lub 12 pól wyboru, po jednym dla każdego miesiąca.

Puste pola w formularzu wprowadzania nie są wyświetlane w witrynie, więc możesz
przechowywać wszystkie pola na jednej długiej liście. Zwykle lepiej jest jednak używać
kategorii dla artykułów, na przykład Kwiaty i Zwierzęta. Pola można przypisać do
więcej niż jednej kategorii. Pola Nazwa łacińska i Siedlisko byłyby więc przypisane
do obu kategorii, ale pole Pora kwitnienia tylko do kategorii Kwiaty.

Jeśli pole nie jest przypisane do grupy, pojawi się w formularzu edycji na karcie
Pola. Jeśli pole jest przypisane do grupy, pojawi się na karcie o tej nazwie. Dlatego
dla grupy Kwiaty właściwe wydaje się utworzenie grupy o nazwie Dane kwiatów
(lub po prostu Kwiaty, chociaż używanie tej samej nazwy dla różnych rzeczy może
wprowadzać zamieszanie). Dla pozostałych wspólnych pól możesz użyć grupy
Przyroda.

### Wspólne elementy

Niektóre elementy tej strony zostały opisane w osobnych artykułach pomocy:

* [Paski narzędzi](jdocmanual?article=help/common-elements/toolbars).
* [Filtry listy](jdocmanual?article=help/common-elements/list-filters).
* [Nagłówki kolumn listy](jdocmanual?article=help/common-elements/list-column-headers).
* [Sortowanie elementów listy](jdocmanual?article=help/common-elements/list-ordering).
* [Paginacja listy](jdocmanual?article=help/common-elements/list-pagination).
* [Przetwarzanie wsadowe listy](jdocmanual?article=help/common-elements/list-batch-process).

### Powiązany artykuł

* Dłuższy przykład użycia [pól i grup pól](jdocmanual?article=user/fields/fields-and-field-groups)
* W artykule w magazynie społeczności znajduje się przykład użycia pól niestandardowych
w kategorii do [utworzenia banera z opisu kategorii Joomla](https://magazine.joomla.org/all-issues/july-2024/create-a-banner-from-joomla-s-category-description).

## Jak uzyskać dostęp

* Wybierz **Treść → Pola** z menu administratora.
* Wybierz **Artykuły** z listy rozwijanej *Artykuły/Kategoria*.
  * Wybierz przycisk **Utwórz** na *pasku narzędzi*, aby dodać nowe pole.
  * Wybierz **Tytuł** z listy, aby edytować istniejące pole.

**Uwaga:** Dostępna jest lista rozwijana umożliwiająca tworzenie pól dla
kategorii oraz poczty w komponencie Kontakt. Przygotowanie odpowiednich nadpisań
szablonów wymaga pewnego doświadczenia w programowaniu.

## Zrzut ekranu

![Lista pól artykułów](../../../pl/images/fields/fields/01-fields-list.png)

Dostępnych jest 16 typów pól, z których każdy jest implementowany jako dodatek.
W przyszłości prawdopodobnie pojawią się kolejne.

*Przetłumaczone przez openai.com*