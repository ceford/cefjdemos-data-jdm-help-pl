<!--
{
    "source": "https://docs.joomla.org/Help4.x:Media:_Options",
    "title": "Media: Opcje",
    "description": " ",
    "author": ""
}
-->

## Opis

Strona *Media: Opcje* służy do ustawiania globalnych parametrów mediów.

### Wspólne elementy

Niektóre aspekty tej strony zostały omówione w oddzielnych artykułach pomocy:

* [Paski narzędzi](jdocmanual?article=help/common-elements/toolbars).
* [Karta uprawnień](jdocmanual?article=help/common-elements/edit-permissions).

## Jak uzyskać dostęp

- W menu administratora wybierz **Treść → Media**.
- Wybierz przycisk **Opcje** na pasku narzędzi.

## Zrzut ekranu

![Opcje mediów](../../../pl/images/media/media-options/01-media-tab.png)

## Pola formularza

### Media

- **Maksymalny rozmiar (w MB)** Użyj zera, aby nie wprowadzać limitu. Uwaga: serwer ma
  maksymalny limit.
- **Ścieżka do folderu plików** Wprowadź ścieżkę do folderu plików względem
  katalogu głównego przestrzeni internetowej. Nie rozpoczynaj ścieżki ukośnikiem.
  Zmiana ścieżki z domyślnej *images* może spowodować uszkodzenie odnośników.
- **Ścieżka do folderu obrazów** Wprowadź ścieżkę do folderu obrazów
  względem katalogu głównego przestrzeni internetowej. Nie rozpoczynaj ścieżki ukośnikiem.
- **Ogranicz przesyłanie** Ogranicz przesyłanie plików przez użytkowników
  o uprawnieniach niższych niż menedżer do obrazów, jeśli `Fileinfo` lub `MIME Magic` nie jest zainstalowane.
  - **Dozwolone rozszerzenia** Ogranicz przesyłanie plików przez użytkowników
    o uprawnieniach niższych niż menedżer do plików znajdujących się na liście.
  - **Sprawdzaj typy MIME** Użyj `Fileinfo` lub `MIME Magic`, aby spróbować
    zweryfikować pliki. Spróbuj wyłączyć tę opcję, jeśli pojawiają się błędy dotyczące nieprawidłowego typu MIME.
- **Dozwolone rozszerzenia obrazów (typy plików)** Rozszerzenia obrazów (typy plików),
  które można przesyłać (oddzielone przecinkami). Są używane do sprawdzania
  prawidłowych nagłówków obrazów i wybierania obrazów.
- **Dozwolone rozszerzenia plików audio (typy plików)** Rozszerzenia plików audio (typy plików),
  które można przesyłać (oddzielone przecinkami). Są używane do sprawdzania
  prawidłowych nagłówków plików audio i wybierania plików audio.
- **Dozwolone rozszerzenia plików wideo (typy plików)** Rozszerzenia plików wideo (typy plików),
  które można przesyłać (oddzielone przecinkami). Są używane do sprawdzania
  prawidłowych nagłówków plików wideo i wybierania plików wideo.
- **Dozwolone rozszerzenia dokumentów (typy plików)** Rozszerzenia dokumentów (typy plików),
  które można przesyłać (oddzielone przecinkami). Są używane do
  sprawdzania prawidłowych nagłówków dokumentów i wybierania dokumentów.
- **Ignorowane rozszerzenia** Ignorowane rozszerzenia plików podczas sprawdzania typów MIME
  i ograniczania przesyłania.
- **Dozwolone typy MIME** Oddzielona przecinkami lista dozwolonych typów MIME do przesyłania.

## Wskazówki

- Jeśli jesteś początkującym użytkownikiem, możesz pozostawić tutaj wartości domyślne,
  dopóki nie dowiesz się więcej o korzystaniu z opcji globalnych.
- Jeśli jesteś zaawansowanym użytkownikiem, możesz zaoszczędzić czas, tworząc tutaj dobre
  wartości domyślne.

*Przetłumaczone przez openai.com*