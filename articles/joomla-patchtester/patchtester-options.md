<!--
{
    "source": "https://docs.joomla.org/Help4.x:Components_Patch_Tester_Options",
    "title": "Opcje testera poprawek",
    "description": " ",
    "author": ""
}
-->

## Opis

*Joomla! Patch Tester* służy testerom do sprawdzania, czy poprawki kodu
przygotowane przez deweloperów rzeczywiście działają zgodnie z założeniami,
bez niepożądanych efektów ubocznych. Strona *Opcje* służy do konfigurowania
połączenia z GitHubem.

### Typowe elementy

Niektóre elementy tej strony zostały omówione w osobnych artykułach pomocy:

* [Paski narzędzi](jdocmanual?article=help/common-elements/toolbars).
* [Karta uprawnień](jdocmanual?article=help/common-elements/edit-permissions).

Więcej informacji: [Prosty przewodnik po testowaniu błędów w Joomla](https://brian.teeman.net/joomla/873-a-dummies-guide-to-joomla-bug-testing)

## Jak uzyskać dostęp

- W menu administratora wybierz **Komponenty → Patch Tester**.
  - Wybierz przycisk *Opcje* na pasku narzędzi.

## Zrzut ekranu

![Formularz opcji Patch Testera](../../../pl/images/joomla-patchtester/patchtester-options/01-github-repository-tab.png)

## Pola formularza

### Karta repozytorium GitHub

- **Repozytorium GitHub** Wartość domyślna to `Joomla! CMS`. Użyj jej.

### Karta uwierzytelniania GitHub

Potrzebujesz konta GitHub i tokena GitHub. Wszystko jest bezpłatne — szczegółowe informacje znajdziesz na karcie uwierzytelniania GitHub.

![Karta uwierzytelniania GitHub opcji Patch Testera](../../../pl/images/joomla-patchtester/patchtester-options/02-github-authentication-tab.png)

- **Metoda uwierzytelniania GitHub** Wybierz metodę Token. Metoda
  danych uwierzytelniających nie będzie działać od września 2020 roku.
- **Token GitHub** Wklej token uzyskany z GitHub.

### Karta ustawień serwera CI

Te ustawienia są używane do automatycznego testowania. Podczas ręcznego
testowania użyj wartości domyślnych.

![Karta ustawień serwera CI GitHub opcji Patch Testera](../../../pl/images/joomla-patchtester/patchtester-options/03-ci-server-settings-tab.png)

- **Adres serwera CI** Wartość domyślna: `https://ci.joomla.org`
- **Przełącz integrację z CI** Wartość domyślna: wyłączona

*Przetłumaczone przez openai.com*