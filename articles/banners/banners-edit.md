<!--
{
    "source": "https://docs.joomla.org/Help4.x:Banners:_Edit",
    "title": "Banery: edycja",
    "description": " ",
    "author": ""
}
-->

## Opis

Służy do dodawania lub edytowania banerów, które mogą być wyświetlane na
witrynie Joomla!. Pamiętaj, aby przed utworzeniem banerów utworzyć co najmniej
jednego klienta banerów i jedną kategorię banerów.

### Wspólne elementy

Niektóre aspekty tej strony zostały omówione w osobnych artykułach
Pomocy:

* [Paski narzędzi](jdocmanual?article=help/common-elements/toolbars).
* [Karta publikowania](jdocmanual?article=help/common-elements/edit-publishing).
* [Wyskakujące okno historii wersji](jdocmanual?article=help/common-elements/edit-version-history).

## Jak uzyskać dostęp

Z menu administratora:
- Wybierz **Komponenty → Banery**, aby przejść do strony listy banerów.
- Wybierz przycisk **Utwórz** na pasku narzędzi, aby utworzyć nowy baner.
- Wybierz **nazwę** banera w kolumnie *Nazwa*, aby edytować istniejący baner.

## Zrzut ekranu

Baner może być klikalnym obrazem lub niestandardowym kodem. Typ obrazu jest
pokazany na poniższym zrzucie ekranu. W przypadku typu niestandardowego pole
wyboru obrazu zostaje zastąpione obszarem tekstowym na kod.

![Karta szczegółów edycji banera](../../../pl/images/banners/banners-edit/01-details-tab.png)

## Pola formularza

- **Nazwa** Nazwa banera. Jest to nazwa, która będzie wyświetlana
  w kolumnie *Nazwa* listy banerów.
- **Alias** Wewnętrzna nazwa elementu. Zwykle można pozostawić to pole
  puste, a Joomla wypełni je wartością domyślną utworzoną na podstawie nazwy,
  zapisaną małymi literami i z myślnikami zamiast spacji.

## Karta szczegółów

### Lewy panel

- **Typ** Typ wyświetlanego banera. Dostępne opcje to plik obrazu lub
  niestandardowy kod HTML.
  - **Obraz** Plik obrazu wyświetlany jako baner. Kliknij przycisk *Wybierz*,
    aby przeglądać i wybrać plik obrazu, który ma być używany. Użyj strony
    Media, aby przesłać pliki obrazów banerów do swojej witryny. Obrazy banerów
    muszą znajdować się w katalogu /images/banners/.
    - **Szerokość** Stała szerokość, do której ma zostać przeskalowany obraz
      banera. Pozostaw to pole puste, jeśli chcesz użyć rzeczywistej szerokości
      pliku obrazu banera.
    - **Wysokość** Stała wysokość, do której ma zostać przeskalowany obraz
      banera. Pozostaw to pole puste, jeśli chcesz użyć rzeczywistej wysokości
      pliku obrazu banera.
    - **Tekst alternatywny** Tekst wyświetlany zamiast obrazu banera
      w przypadku, gdy obraz nie może zostać wyświetlony.
    - **Tekst alternatywny** Tekst alternatywny dla obrazu banera.
  - **Niestandardowy** Wybierz opcję Niestandardowy, jeśli chcesz wprowadzić
    niestandardowy kod banera.
    - **Niestandardowy kod** Użyj {CLICKURL} i {NAME}, aby wstawić odpowiednio
      wartości „Adres URL kliknięcia” i „Nazwa” do niestandardowego kodu. Na przykład:<br>
      `<a href=`&#34;`{CLICKURL}"><img src=`&#34;`enter url to image" alt="{NAME}" title="{NAME}"></a>`.
      Inną opcją jest wprowadzenie niestandardowego kodu HTML. Na przykład:<br>
      `<div class="yourclass"><a href=`&#34;`https://yourdomain.com"><img src=`&#34;`pathofyourimage"></a></div>`
- **Adres URL kliknięcia** Adres URL, do którego nastąpi przejście po
  kliknięciu banera przez użytkownika.
- **Opis** Wprowadź opis banera.

### Prawy panel

- **Stan** Stan publikacji elementu.
- **Przypięty** Określa, czy baner jest *przypięty*. Jeśli
  jeden lub więcej banerów w kategorii jest oznaczonych jako *przyklejone*,
  będą one miały pierwszeństwo przed banerami, które nie są przyklejone.
    - Na przykład, jeśli dwa banery w kategorii są przypięte, a trzeci baner
      nie jest przypięty, trzeci baner nie zostanie wyświetlony, jeśli ustawienie
      modułu wyświetlania banerów to *Przypięte, losowo* lub *Przypięte, według kolejności*.
      Wyświetlane będą tylko dwa przypięte banery. Jeśli przypięte banery mają stałą
      liczbę wyświetleń, po wykorzystaniu wszystkich tych wyświetleń przypięte banery
      przestaną być wyświetlane, a nieprzypięte banery zaczną być wyświetlane automatycznie.
- **Język** Język elementu.
- **Uwaga dotycząca wersji** Opcjonalne pole służące do identyfikowania tej wersji elementu
  w oknie historii wersji elementu.

### Karta Szczegóły banera

![Karta edycji szczegółów banera](../../../pl/images/banners/banners-edit/02-banner-details-tab.png)

- **Maks. wyświetlenia** Liczba wyświetleń zakupionych dla tego
  banera. Wyświetlenia to liczba przypadków, w których baner zostanie
  wyświetlony na stronie. Zaznacz pole wyboru „Bez ograniczeń”, jeśli dozwolona
  jest nieograniczona liczba wyświetleń.
- **Łączna liczba wyświetleń** Liczba przypadków, w których ten baner został
  wyświetlony użytkownikowi na stronie internetowej. Nie można wprowadzić
  wartości. Możesz wyzerować tę liczbę, naciskając przycisk „Resetuj
  wyświetlenia”.
- **Łączna liczba kliknięć** Liczba przypadków, w których kliknięto ten baner. Nie
  można wprowadzić wartości. Możesz wyzerować tę liczbę, naciskając przycisk
  *Resetuj kliknięcia*.
- **Klient** Klient dla tego banera. Wybierz jednego z listy rozwijanej
  istniejących klientów.
- **Typ zakupu:** Typ zakupu banera. Służy do wskazania, w jaki sposób klient banera zakupił czas wyświetlania banera.
- **Śledź wyświetlenia** Określa, czy śledzić liczbę przypadków, w których
  baner jest wyświetlany odwiedzającym witrynę.
- **Śledź kliknięcia** Określa, czy śledzić liczbę przypadków, w których
  odwiedzający witrynę klikają baner.

## Wskazówki

- Banery są umieszczane na określonych stronach przez dodanie modułów typu *Banery*
  za pomocą listy modułów.
- Jeśli masz serię banerów, które chcesz wyświetlać na jednej
  lub większej liczbie stron w losowej kolejności:
  1.  Utwórz banery, które chcesz uwzględnić, upewniając się, że mają
      tego samego klienta i kategorię.
  2.  Utwórz moduł banerów dla tego klienta i kategorii, a w sekcji
      Przypisanie do menu wybierz pozycje menu, na których ma być wyświetlany moduł.
  3.  W module banerów ustaw wartość *Losowość* na *Przyklejony, losowo*.

  Przy tych ustawieniach różne banery dla tego klienta i kategorii
  będą wyświetlane na wybranych stronach w losowej kolejności.

*Przetłumaczone przez openai.com*