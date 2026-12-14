# Kompozyt - koszt zlecenia naprawy (Jakub Banasiewicz)

Wzorzec w raporcie: [wzorce-klient.html](https://bqcc.github.io/IO-TEST-/wzorce/wzorce-klient.html)
(sekcja "Kompozyt", pod Prototypem) oraz [raport.html](https://bqcc.github.io/IO-TEST-/raport.html),
artykuł "Wzorce projektowe".

**W skrócie:** Kompozyt pozwala policzyć koszt całego zlecenia jednym wywołaniem
`calculateCost()`. Zlecenie pyta o koszt swoje naprawy i kosztorysy, a one pytają swoje pozycje
części. Zlecenie nie musi wiedzieć, z czego dokładnie się składa.

## Najpierw: co to jest wzorzec strukturalny

Wzorce kreacyjne (np. Prototyp, który był wcześniej) mówią, **jak tworzyć obiekty**. Wzorce
strukturalne mówią, **jak łączyć klasy i obiekty w większe całości**, żeby razem dobrze
współpracowały. Kompozyt jest jednym z nich: łączy obiekty w drzewo.

## Co to jest Kompozyt - wersja "na chłopski rozum"

Wyobraź sobie paczkę, w której są mniejsze paczki, a w nich rzeczy. Żeby poznać wagę całej
paczki, nie musisz wiedzieć, co jest w środku. Pytasz każdą zawartość "ile ważysz?":

- rzecz odpowiada od razu (zna swoją wagę),
- mniejsza paczka pyta swoją zawartość i dodaje wyniki.

Wszyscy odpowiadają na **to samo pytanie**, więc rzecz i paczkę traktuje się tak samo. To jest
cała idea Kompozytu. W naszym systemie pytaniem jest "ile kosztujesz?", czyli metoda
`calculateCost()`.

Dwa pojęcia, które trzeba znać:

- **liść** - element, który nie ma nic w środku i sam liczy wynik (rzecz w paczce),
- **kompozyt** - element, który zawiera inne elementy i liczy wynik, pytając je (paczka).

## Problem

Klient chce mieć kontrolę nad końcowym kosztem naprawy. W systemie widać to w dwóch przypadkach
użycia klienta:

- **"Śledź status zlecenia naprawy", krok 4** - system pokazuje bieżący koszt zlecenia,
- **"Zaakceptuj kosztorys dodatkowych prac", kroki 7-8** - po akceptacji kosztorysu system dodaje
  prace z kosztorysu do zlecenia i przelicza koszt. **Przepływ alternatywny 3**: odrzucony
  kosztorys nie zmienia kosztu.

To samo podsumowanie widzi manager w "Wystaw fakturę" (krok 4: "robocizna według cennika, użyte
części, zaakceptowane kosztorysy").

Koszt zlecenia składa się z różnych rzeczy, które liczy się różnie:

| Element | Jak liczy koszt |
|---|---|
| naprawa (`Repair`) | robocizna według cennika + koszt użytych części |
| kosztorys (`CostEstimate`) | usługi z cennika (na szacowany czas) + koszt wycenianych części |
| pozycja części (`PartItem`) | cena części razy ilość |

Gdyby zlecenie liczyło wszystko samo, musiałoby znać budowę każdej z tych klas, osobno sumować
naprawy i osobno kosztorysy, a każdy nowy rodzaj elementu kosztu wymagałby zmiany kodu
zlecenia.

## Jak to wygląda na przykładzie

To jest dokładnie przykład z testów. Zlecenie ma jedną naprawę i jeden zaakceptowany kosztorys:

```
Zlecenie                                   920 zł
├── Naprawa "Wymiana przednich tarcz"      660 zł
│   ├── robocizna: 2 h x 150 zł            300 zł
│   └── PartItem: tarcza TH-200 x 2        360 zł
└── Kosztorys "Pęknięty przewód"           260 zł
    ├── odpowietrzenie (cena stała)         80 zł
    ├── wymiana przewodu: 1 h x 120 zł     120 zł
    └── PartItem: przewód PH-15 x 1         60 zł
```

Wywołanie `order.calculateCost()` "schodzi" po tym drzewie w dół i sumuje wyniki w górę.

## Jak to działa

| Element wzorca | Klasa w kodzie | Co robi |
|---|---|---|
| komponent | interfejs `CostElement` | ma jedną metodę `calculateCost()`; wszystko, co ma koszt, ją implementuje |
| liść | `PartItem` | nie ma elementów w środku, zwraca `part.getPrice() * quantity` |
| kompozyt | `Repair` | robocizna `service.calculatePrice(workTime)` + suma `calculateCost()` swoich pozycji części |
| kompozyt | `CostEstimate` | `calculateLaborCost()` + `calculatePartsCost()`; części liczy, pytając swoje `PartItem` |
| kompozyt najwyższego poziomu (korzeń drzewa) | `RepairOrder` | trzyma listę `List<CostElement>` i sumuje koszty jej elementów |

Najważniejszy kawałek kodu, czyli metoda zlecenia:

```java
private List<CostElement> costElements = new ArrayList<>();

public double calculateCost() {
    double cost = 0;
    for (CostElement element : costElements) {
        cost += element.calculateCost();
    }
    return cost;
}
```

Zwróć uwagę, że lista jest typu `CostElement`, a nie `Repair` czy `CostEstimate`. Zlecenie nie
sprawdza, czy element to naprawa, czy kosztorys (nie ma tu żadnego `if` ani `instanceof`). Po
prostu pyta każdy element o koszt.

Do listy trafiają elementy na dwa sposoby:

- `addRepair(repair)` - mechanik zapisał naprawę,
- `decideOnEstimate(estimate, accepted)` - klient zdecydował o kosztorysie:
  - `true` (akceptacja, kroki 7-8): kosztorys dostaje status `ACCEPTED` i trafia do listy,
  - `false` (odrzucenie, przepływ alternatywny 3): kosztorys dostaje status `REJECTED` i **nie**
    trafia do listy, więc koszt zlecenia się nie zmienia.

## Skąd się wzięły te klasy

Nic nie zostało wymyślone. Klasy pochodzą z zespołowego diagramu klas:

- `RepairOrder`, `Repair`, `CostEstimate`, `EstimateStatus` - obszar mechanika,
- `PartItem`, `SparePart` - obszar magazyniera,
- `ServiceItem` - obszar managera (cennik).

Metodę `calculateCost()` mają w diagramie klas już `RepairOrder`, `Repair` i `PartItem`. Wzorzec
dodaje tylko wspólny interfejs `CostElement`, który tę metodę "spina". Jedyne nowe pole to lista
`costElements` w zleceniu.

Uproszczenia względem diagramu klas (opisane też w raporcie):

- `calculateCost()` w kosztorysie odpowiada metodzie `calculateTotal()` z diagramu klas,
- `decideOnEstimate()` dostaje obiekt kosztorysu, a nie jego numer,
- klasy mają tylko pola potrzebne do liczenia kosztu.

## Dlaczego to nie jest "zabroniony" wzorzec

Wytyczne zabraniają wzorców dotyczących bazy danych, uprawnień użytkowników, interfejsu
użytkownika oraz opcji "Cofnij zmiany". Ten Kompozyt nie dotyczy żadnej z tych rzeczy. Dotyczy
logiki biznesowej warsztatu: **jak policzyć koszt zlecenia** i co się dzieje z kosztem po
akceptacji albo odrzuceniu kosztorysu.

## Diagram

Pełny diagram PlantUML jest w raporcie. Ten sam diagram w wersji, którą GitHub pokazuje od razu:

```mermaid
classDiagram
    class CostElement {
        <<interface>>
        +calculateCost() double
    }
    class RepairOrder {
        -costElements : List~CostElement~
        +addRepair(repair : Repair) void
        +decideOnEstimate(estimate : CostEstimate, accepted : boolean) void
        +calculateCost() double
    }
    class Repair {
        -service : ServiceItem
        -description : String
        -workTime : double
        -usedParts : List~PartItem~
        +addUsedPart(part : SparePart, quantity : int) void
        +calculateCost() double
    }
    class CostEstimate {
        -faultDescription : String
        -services : List~ServiceItem~
        -parts : List~PartItem~
        -status : EstimateStatus
        +addService(service : ServiceItem) void
        +addPart(part : SparePart, quantity : int) void
        +calculateLaborCost() double
        +calculatePartsCost() double
        +calculateCost() double
        +accept() void
        +reject() void
    }
    class PartItem {
        -part : SparePart
        -quantity : int
        +calculateCost() double
    }
    class ServiceItem {
        -name : String
        -rate : double
        -fixedPrice : boolean
        -estimatedTime : double
        +calculatePrice(workTime : double) double
    }
    class SparePart {
        -catalogNumber : String
        -name : String
        -price : double
    }
    class EstimateStatus {
        <<enumeration>>
        PENDING
        ACCEPTED
        REJECTED
    }
    CostElement <|.. RepairOrder
    CostElement <|.. Repair
    CostElement <|.. CostEstimate
    CostElement <|.. PartItem
    RepairOrder "1" *-- "0..*" CostElement : zawiera
    Repair "1" *-- "0..*" PartItem : zużywa
    CostEstimate "1" *-- "0..*" PartItem : wycenia
    Repair "0..*" --> "1" ServiceItem : według usługi
    CostEstimate "0..*" --> "1..*" ServiceItem : wycenia
    CostEstimate --> "1" EstimateStatus : ma
    PartItem "0..*" --> "1" SparePart : dotyczy
```

### Strzałki

| Strzałka | Rodzaj | Znaczenie |
|---|---|---|
| przerywana z pustym trójkątem do `CostElement` | realizacja (implementacja interfejsu) | `RepairOrder`, `Repair`, `CostEstimate` i `PartItem` implementują `CostElement`, więc wszystkie mają `calculateCost()` |
| `RepairOrder` z pełnym rombem do `CostElement`, "zawiera" | kompozycja | zlecenie zawiera elementy kosztu; **to jest serce wzorca**: kompozyt trzyma listę elementów typu, który sam implementuje |
| `Repair` / `CostEstimate` z pełnym rombem do `PartItem` | kompozycja | naprawa i kosztorys mają swoje pozycje części; pozycja części należy tylko do nich |
| `Repair` / `CostEstimate` ciągła do `ServiceItem` | asocjacja | naprawa i kosztorys wskazują usługi z cennika |
| `PartItem` ciągła do `SparePart`, "dotyczy" | asocjacja | pozycja wskazuje część z katalogu magazynu |

**Dlaczego kompozycja (pełny romb), a nie agregacja (pusty)?** Pozycja części (np. "tarcza x 2")
istnieje tylko w tej jednej naprawie. Gdy usuniemy naprawę, jej pozycje też nie mają sensu. To
inaczej niż usługa z cennika (`ServiceItem`), która istnieje niezależnie od napraw - dlatego do
niej idzie zwykła asocjacja.

### Numerki (liczności)

- **`RepairOrder "1" -> "0..*" CostElement`** - jedno zlecenie ma dowolnie wiele elementów
  kosztu; zaraz po utworzeniu zlecenia lista jest pusta (koszt 0 zł).
- **`Repair "1" -> "0..*" PartItem`** - naprawa może nie zużyć żadnej części (np. sama
  diagnostyka) albo wiele.
- **`CostEstimate "0..*" -> "1..*" ServiceItem`** - kosztorys ma co najmniej jedną usługę, tak jak
  w zespołowym diagramie klas.
- **`PartItem "0..*" -> "1" SparePart`** - pozycja dotyczy dokładnie jednej części, a ta sama
  część może być w wielu pozycjach.

## Różnica między liściem a kompozytem

**`PartItem` (liść)** nie ma nic w środku. Na pytanie "ile kosztujesz?" odpowiada od razu:
cena części razy ilość.

**`Repair`, `CostEstimate`, `RepairOrder` (kompozyty)** mają w środku inne elementy. Na to samo
pytanie odpowiadają, pytając swoje elementy i dodając wyniki (naprawa i kosztorys dodają jeszcze
robociznę).

Dla kogoś, kto woła `calculateCost()`, nie ma różnicy, czy pyta liść, czy kompozyt. To właśnie
daje wzorzec.

## Testy

Pięć testów JUnit 5 w klasie `RepairOrderCompositeTest` (wszystkie przechodzą):

1. `testPartItemCost` - liść: 2 tarcze po 180 zł = 360 zł.
2. `testRepairCostIncludesLaborAndParts` - naprawa: 2 h x 150 zł + 360 zł = 660 zł; zlecenie z
   tą naprawą też kosztuje 660 zł.
3. `testEstimateCost` - kosztorys: robocizna 80 + 120 = 200 zł, części 60 zł, razem 260 zł.
4. `testAcceptedEstimateIsAddedToOrderCost` - po akceptacji kosztorys ma status `ACCEPTED`, a
   koszt zlecenia rośnie do 660 + 260 = 920 zł (kroki 7-8).
5. `testRejectedEstimateDoesNotChangeOrderCost` - po odrzuceniu status `REJECTED`, a koszt
   zlecenia zostaje 660 zł (przepływ alternatywny 3).

## Wersja na głos (ok. 30 sekund)

> Klient śledzi bieżący koszt zlecenia i akceptuje kosztorysy dodatkowych prac. Koszt zlecenia
> ma budowę drzewa: zlecenie składa się z napraw i zaakceptowanych kosztorysów, a one z pozycji
> części. Zastosowałem Kompozyt: wszystkie te klasy implementują interfejs CostElement z metodą
> calculateCost. PartItem jest liściem i liczy cenę razy ilość, a naprawa, kosztorys i zlecenie
> są kompozytami, które pytają swoje elementy i sumują wynik. Dzięki temu zlecenie nie musi
> wiedzieć, czy element to naprawa, czy kosztorys, a po akceptacji kosztorysu wystarczy dodać
> go do listy.

## Możliwe pytania prowadzącego

- **"Gdzie tu jest drzewo?"** Zlecenie to korzeń, naprawy i kosztorysy to gałęzie, pozycje części
  to liście. Zlecenie trzyma listę `CostElement`, więc w przyszłości mogłoby zawierać też inny
  kompozyt, a kod liczenia by się nie zmienił.
- **"Dlaczego `ServiceItem` nie implementuje `CostElement`?"** Usługa z cennika sama nie ma
  jednego kosztu. Jej cena zależy od czasu pracy konkretnej naprawy
  (`calculatePrice(workTime)`). Koszt ma dopiero naprawa albo kosztorys, który tę usługę użył.
- **"Po co `RepairOrder` implementuje `CostElement`, skoro nikt go nie dodaje do listy?"**
  Zlecenie jest korzeniem drzewa i też odpowiada na pytanie o koszt tą samą metodą. Każdy, kto
  potrzebuje kosztu (status zlecenia u klienta, faktura u managera), pyta je tak samo jak każdy
  inny element.
- **"Czym to się różni od Dekoratora?"** Dekorator opakowuje **jeden** obiekt i dokłada mu
  zachowanie. Kompozyt zawiera **wiele** elementów i łączy ich wyniki (tu: sumuje koszty).
- **"Co się stanie z odrzuconym kosztorysem?"** Dostaje status `REJECTED` i nie trafia do listy
  zlecenia, więc nie wpływa na koszt (przepływ alternatywny 3).
- **"W diagramie klas zlecenie ma osobne kompozycje z `Repair` i `CostEstimate`. Gdzie one
  są?"** Wzorzec zastępuje je przy liczeniu kosztu jedną listą `CostElement`. W tej liście są
  tylko elementy, które mają wpływ na koszt: naprawy i **zaakceptowane** kosztorysy. Kod w
  raporcie jest uproszczony do liczenia kosztu, dlatego nie przechowuje odrzuconych kosztorysów.
- **"Jak dodać nowy rodzaj kosztu?"** Wystarczy nowa klasa implementująca `CostElement`. Kodu
  `RepairOrder.calculateCost()` nie trzeba zmieniać.
