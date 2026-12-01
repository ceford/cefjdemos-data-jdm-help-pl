<!--
{
    "source": "https://docs.joomla.org/Help4.x:Joomla_Update:_Options",
    "title": "Aktualizacja Joomla: opcje",
    "description": " ",
    "author": ""
}
-->

## Opis

Strona „Aktualizacja Joomla: opcje” służy do ustawiania parametrów 
sterujących procesem aktualizacji rdzenia Joomla.

### Elementy wspólne

Niektóre aspekty tej strony zostały omówione w osobnych artykułach pomocy:

* [Paski narzędzi](jdocmanual?article=help/common-elements/toolbars)

## Jak uzyskać dostęp

- W menu administratora wybierz **System → Panel aktualizacji → Joomla**. Następnie...
  - Wybierz przycisk **Opcje** na pasku narzędzi.

## Zrzut ekranu

![Opcje aktualizacji Joomla — źródło aktualizacji](../../../pl/images/joomla-update/joomla-update-options/01-update-source.png)

## Pola formularza

### Karta Źródło aktualizacji

- **Kanał aktualizacji**
  - **Domyślny** To ustawienie powoduje wyświetlanie przez Joomla powiadomienia, gdy dla bieżącej wersji głównej dostępna jest nowa wersja pomniejsza lub poprawkowa. 
  - **Następna wersja Joomla** To ustawienie powoduje wyświetlanie przez Joomla powiadomienia, gdy dostępna jest nowa stabilna wersja główna, a wszystkie istniejące wersje pomniejsze i rozszerzenia są aktualne.
  - **Niestandardowy adres URL** Dla deweloperów Joomla. Pojawi się więcej pól.
- **Minimalna stabilność** Minimalny poziom stabilności aktualizacji rozszerzeń, które chcesz wyświetlać. Wersja rozwojowa jest najmniej stabilna, a stabilna ma jakość produkcyjną. Jeśli rozszerzenie nie określa poziomu, przyjmuje się, że jest stabilne.
  - **Rozwojowa** Dla witryn deweloperów Joomla.
  - **Alfa** Dla witryn testujących wersje alfa.
  - **Beta** Dla witryn testujących wersje beta.
  - **Kandydat do wydania** Dla witryn testujących kandydatów do wydania.
  - **Stabilna** Dla witryn produkcyjnych.
- **Niestandardowy adres URL** Jeśli w polu Kanał aktualizacji wybrano niestandardowy adres URL, pojawi się tutaj pole do wprowadzenia adresu URL.
- **Pole wyboru potencjalnie niezgodnych rozszerzeń** Wyświetla pole wyboru podczas kontroli przed aktualizacją, jeśli którekolwiek z rozszerzeń zainstalowanych w witrynie jest potencjalnie niezgodne z wersją Joomla, do której przeprowadzasz aktualizację. 
  *Uwaga:* pole wyboru jest wyświetlane podczas aktualizacji do nowej rodziny wersji Joomla (wersji pomniejszej lub głównej).
- **Pole wyboru potwierdzenia kopii zapasowej** Wyświetla pole wyboru umożliwiające potwierdzenie wykonania kopii zapasowej i gotowości do aktualizacji w ostatnim kroku przed faktycznym zastosowaniem aktualizacji. 

### Karta Aktualizacje automatyczne

*Aktualizacje automatyczne są dostępne od Joomla 5.4 dla witryn publicznie dostępnych w internecie. Jeśli witryna znajduje się za zaporą sieciową lub nie jest publicznie dostępna, na przykład w lokalnym środowisku testowym, należy aktualizować ją ręcznie.*

![Opcje aktualizacji Joomla — źródło aktualizacji](../../../pl/images/joomla-update/joomla-update-options/02-automated-updates.png)

- **Aktualizacja automatyczna** Ustawienie opcji na *Tak* spowoduje automatyczną aktualizację witryny do najnowszej wersji pomniejszej lub poprawkowej (w tym poprawek bezpieczeństwa), gdy tylko stanie się ona dostępna. Wersje główne nie są uwzględniane.
- **Token aktualizacji** Jest to token identyfikujący tę witrynę. Jest tworzony przez zdalny serwer aktualizacji Joomla i użytkownik nie może go zmienić.
- **Ostatnie sprawdzenie** Najnowsza data kontaktu witryny z serwerem aktualizacji.
- **Wyślij wiadomość e-mail do grup użytkowników** Wszyscy użytkownicy należący do wybranych grup otrzymają wiadomości e-mail o pomyślnych lub nieudanych aktualizacjach automatycznych. Jeśli nie zostaną znalezieni żadni użytkownicy, wiadomości e-mail zostaną wysłane do wszystkich superużytkowników. Odbiorcy muszą mieć włączoną opcję Odbieraj wiadomości systemowe.

Aby uzyskać więcej informacji, użyj przycisku *Przełącz pomoc kontekstową*.

*Przetłumaczone przez openai.com*