<!--
{
    "source": "https://docs.joomla.org/Help4.x:Joomla_Update",
    "title": "Aktualizacja Joomla: Wprowadzenie",
    "description": " ",
    "author": ""
}
-->

## Opis

Ta strona umożliwia aktualizację Joomla! za pomocą pakietu aktualizacyjnego z
repozytorium kodu Joomla!. Najlepiej i najbezpieczniej jest pozwolić Joomla na
samodzielną aktualizację przy użyciu tej metody.

## Jak uzyskać dostęp

W **Pulpicie głównym → Panelu powiadomień** ikona Joomla będzie zawierać
jeden z dwóch komunikatów:
- **Joomla jest aktualna**
- **X.Y.Z dostępna — Aktualizuj teraz!**

Wybierz ikonę.

Ponadto w **System → Panel aktualizacji → Joomla** zostanie wyświetlony
znacznik wyboru, oznaczający, że system jest aktualny, lub numer wersji,
oznaczający, że dostępna jest nowa wersja.

## Zrzut ekranu

Jeśli Twoja witryna jest aktualna, zobaczysz ten ekran:

![Przesyłanie i aktualizacja — aktualna wersja](../../../en/images/joomla-update/joomla-update/01-upload-update-up-to-date.png)

Jeśli dostępna jest aktualizacja, zobaczysz ten ekran:

![Przesyłanie i aktualizacja — dostępna aktualizacja](../../../en/images/joomla-update/joomla-update/02-upload-update-available.png)

Jeśli aktualizujesz wersję główną lub poboczną, zobaczysz ekran sprawdzania
wstępnego przed aktualizacją:

![Przesyłanie i aktualizacja — sprawdzanie wstępne przed aktualizacją](../../../en/images/joomla-update/joomla-update/03-upload-update-pre-update-check.png)

Wybierz każdą z trzech pozycji menu, aby sprawdzić, czy coś wymaga uwagi.

## Rozpoczęcie aktualizacji

Jeśli nie korzystasz z najnowszej wersji Joomla, możesz zainstalować
najnowszą aktualizację z tej strony. Aby to zrobić, upewnij się, że utworzono
kopię zapasową, i zaznacz pole wyboru **Mam świadomość...**, aby potwierdzić
wykonanie tej czynności. Następnie wybierz przycisk **Rozpocznij aktualizację**,
a Joomla zainstaluje najnowszą wersję.

Podczas trwania aktualizacji na ekranie aktualizacji wyświetlany jest pasek
postępu.

### Prześlij i zaktualizuj

Możesz użyć tego przycisku, aby zaktualizować Joomla, jeśli Twój serwer jest
za zaporą sieciową lub z innego powodu nie może połączyć się z serwerami
aktualizacji. Najpierw pobierz pakiet aktualizacyjny Joomla w formacie ZIP z
oficjalnej strony pobierania Joomla.

Wartości *upload_max_filesize* i *post_max_size* w PHP muszą być ustawione na 64Mb,
a limit pamięci PHP na 256 Mb. W przeciwnym razie aktualizacja może się nie
powieść. To jeden z dobrych powodów, aby wykonać kopię zapasową!

![Prześlij i zaktualizuj — przesyłanie i instalacja](../../../en/images/joomla-update/joomla-update/04-upload-update-upload-install.png)

## Opcje aktualizacji

Przycisk opcji na pasku narzędzi umożliwia wybranie typu aktualizacji:

- **Domyślna** Ta opcja jest używana w witrynach skonfigurowanych tak, aby pozostać przy zainstalowanej wersji.
- **Joomla Next** Ta opcja jest używana w witrynach, które zwykle przechodzą do następnej wersji głównej natychmiast po wydaniu stabilnej wersji.
- **Niestandardowy adres URL** Dla programistów, aby wybrać źródło aktualizacji.

*Przetłumaczone przez openai.com*