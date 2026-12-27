<!--
{
    "source": "https://guide.joomla.org/help-pages-references/workflows/workflow-editor",
    "title": "Edytor przep\u0142ywu pracy",
    "description": "",
    "author": ""
}
-->

## Opis

Edytor przepływu pracy przedstawia przepływ pracy w postaci diagramu. Etapy są polami, a przejścia liniami między nimi. Etapy i przejścia można dodawać, edytować, przesuwać i usuwać na diagramie, zamiast na osobnych listach.

### Samouczki

* [Przepływ publikacji](jdocmanual?article=user/workflows/workflow).
* [Scenariusze przepływu pracy](jdocmanual?article=user/workflows/workflow-scenarios).

### Powiązane strony pomocy

* [Przepływy pracy](jdocmanual?article=help/workflows/workflows).
* [Etapy](jdocmanual?article=help/workflows/stages-basic-workflow).
* [Przejścia](jdocmanual?article=help/workflows/transitions-basic-workflow).

## Jak uzyskać dostęp

- Włącz przepływy pracy w **Treść → Artykuły → Opcje → Karta integracji** w
  menu administratora. Następnie...
- Wybierz **Treść → Przepływy pracy** w menu administratora.
- Wybierz przycisk w kolumnie **Graph** przepływu pracy.

## Zrzut ekranu

![edytor przepływu pracy z trzema etapami i trzema przejściami](../../../pl/images/workflows/workflow-editor/01-workflow-editor.png)

## Diagram

Nad diagramem widać nazwę przepływu pracy, informację, czy jest włączony, oraz liczbę etapów i przejść.

- **Etap** Pole z nazwą etapu i jego stanem: Enabled (włączony) lub Disabled (wyłączony). Etap dla nowych elementów jest oznaczony jako Default (domyślny).
- **Przejście** Linia ze strzałką od bieżącego etapu do etapu docelowego. Nazwa przejścia znajduje się na linii. Wyłączone przejście ma linię przerywaną.
- **From Any** (z dowolnego) To fioletowe pole nie jest etapem. Linie wychodzące z tego pola to przejścia, których można użyć na każdym etapie.

## Dodawanie etapu

1. Wybierz **Add Stage**.
2. Wypełnij formularz i wybierz **Zapisz i zamknij**.
3. Przeciągnij nowy etap w odpowiednie miejsce.

## Dodawanie przejścia

Można to zrobić na dwa sposoby:

- Wskaż włączony etap. Na jego krawędzi pojawią się zielone punkty. Przeciągnij od punktu do innego włączonego etapu. Otworzy się formularz z wypełnionymi oboma etapami.
- Wybierz **Add Transition** i w formularzu ustaw pola **Bieżący etap** i **Etap docelowy**. Wybierz **Wszystkie** jako bieżący etap, aby przejście było możliwe z dowolnego etapu.

Wypełnij pozostałą część formularza i wybierz **Zapisz i zamknij**. W formularzu określa się też, co robi przejście i kto może go używać.

## Edytowanie lub usuwanie etapu albo przejścia

Wskaż etap lub nazwę przejścia i wybierz przycisk z trzema kropkami. Następnie wybierz edycję lub usunięcie.

![menu etapu z opcjami Edit Stage i Remove Stage](../../../pl/images/workflows/workflow-editor/02-workflow-editor-menu.png)

- Nie można usunąć etapu domyślnego. Najpierw ustaw inny etap jako domyślny.
- Nie można usunąć etapu, który ma przejścia. Najpierw usuń jego przejścia.
- Usunięte etapy i przejścia trafiają do kosza i nie są już widoczne na diagramie. Aby je przywrócić lub trwale usunąć, otwórz listę etapów lub przejść, wybierz **Opcje filtru** i ustaw stan **W koszu**.

## Układanie diagramu

- **Przesuwanie etapu** Przeciągnij etap. Nowe położenie zostanie automatycznie zapisane po kilku sekundach. Przed zamknięciem edytora poczekaj na komunikat **All changes saved.** w prawym górnym rogu.
- **Przesuwanie widoku** Przeciągnij tło lub przeciągnij w małym podglądzie w lewym dolnym rogu.
- **Powiększenie** Użyj przycisków plus i minus w prawym dolnym rogu. Przycisk pod nimi, **Fit View**, pokazuje cały diagram.
- **Podgląd** Wybierz przycisk przy podglądzie, aby go ukryć lub pokazać.

Położenie zmienia tylko wygląd diagramu, a nie działanie przepływu pracy.

## Wyświetlanie diagramu w artykule

Autorzy i redaktorzy również mogą zobaczyć diagram, ale nie mogą zmieniać przepływu pracy. Otwórz artykuł w panelu administracyjnym lub w witrynie i wybierz **Graph View** obok pola **Etap przepływu pracy**. Diagram pokazuje, dokąd artykuł może przejść dalej.

## Pasek narzędzi

- **Zamknij** Powrót do listy przepływów pracy.
- **Pomoc** Otwiera tę stronę pomocy.
- **Shortcuts** Pokazuje skróty klawiaturowe.

## Skróty klawiaturowe

| Klawisz | Działanie |
| --- | --- |
| Alt + N | Dodaj etap |
| Alt + M | Dodaj przejście |
| Tab | Przejdź do następnej grupy: przyciski, etapy, przejścia |
| Klawisze strzałek | Przejdź do następnego lub poprzedniego elementu w grupie |
| Enter lub spacja | Zaznacz etap lub przejście i otwórz jego menu |
| E | Edytuj zaznaczony etap lub zaznaczone przejście |
| Delete lub Backspace | Usuń zaznaczony etap lub zaznaczone przejście |
| Shift + klawisze strzałek | Przesuń zaznaczony etap. Jeśli nic nie jest zaznaczone: przesuń widok |
| Escape | Wyczyść zaznaczenie |
| `+` lub `=` | Powiększ |
| `-` lub `_` | Pomniejsz |
| F | Dopasuj cały diagram do widoku |

## Wskazówki

- Dostępne działania zależą od uprawnień. Jeśli nie możesz tworzyć elementów w przepływie pracy, przyciski **Add Stage** i **Add Transition** nie są wyświetlane.
- Edytor jest dostępny od wersji Joomla 6.1.
