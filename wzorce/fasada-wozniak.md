# Fasada - przyjęcie pojazdu do warsztatu (Dawid Woźniak)

Wzorzec w raporcie: [wzorce-manager.html](https://bqcc.github.io/IO-TEST-/wzorce/wzorce-manager.html)
(sekcja "Fasada", pod Singletonem) oraz [raport.html](https://bqcc.github.io/IO-TEST-/raport.html),
artykuł "Wzorce projektowe".

**W skrócie:** Fasada `VehicleIntakeFacade` ma jedną metodę `createOrder()`, która wykonuje
cały proces tworzenia zlecenia z rezerwacji: sprawdza warunki, aktualizuje przebieg, tworzy
zlecenie, zapisuje je i zamyka rezerwację. Formularz managera woła tylko tę jedną metodę.

## Najpierw: co to jest wzorzec strukturalny

Wzorce kreacyjne (np. Singleton, który był wcześniej) mówią, **jak tworzyć obiekty**. Wzorce
strukturalne mówią, **jak łączyć klasy i obiekty w większe całości**. Fasada jest wzorcem
strukturalnym, bo stawia jedną klasę "przed" grupą innych klas.

## Co to jest Fasada - wersja "na chłopski rozum"

Fasada budynku to jego front: widzisz ładną ścianę z wejściem, a nie rury, kable i konstrukcję w
środku.

Przykład z życia: oddajesz auto do warsztatu. Nie chodzisz sam do kierownika, mechanika i
recepcji. Mówisz jednej osobie przy ladzie "przywiozłem auto na wizytę", a ona sprawdza
rezerwację, zapisuje przebieg, zakłada zlecenie i przekazuje je mechanikowi. Ta osoba to fasada.

W programowaniu:

- **podsystem** - grupa klas, które razem coś robią,
- **fasada** - jedna klasa z prostą metodą, która woła klasy podsystemu we właściwej kolejności,
- **klient fasady** - kod, który woła fasadę zamiast wielu klas podsystemu (tu: formularz
  managera).

W materiałach fasada biura podróży rezerwuje całą podróż jednym wywołaniem. U nas fasada
"przyjmuje pojazd" jednym wywołaniem.

## Problem

Przypadek użycia managera **"Utwórz zlecenie naprawy na podstawie rezerwacji"**. Manager jedną
decyzją - **zapisaniem zlecenia (krok 9)** - uruchamia operacje na klasach z dwóch obszarów
systemu:

| Klasa | Obszar | Co trzeba z nią zrobić |
|---|---|---|
| `Appointment` (rezerwacja) | klient | sprawdzić, czy potwierdzona; na końcu oznaczyć jako zrealizowaną |
| `Vehicle` (pojazd) | klient | zapisać nowy przebieg |
| `Mechanic` | mechanik | sprawdzić, czy jest obecny w dniu wizyty |
| `RepairOrder` (zlecenie) | mechanik | utworzyć ze statusem "przyjęte" |
| `RepairOrderService` (rejestr zleceń) | mechanik | zapisać zlecenie |

Kroki muszą być wykonane w odpowiedniej kolejności i pod warunkami:

- **przepływ alternatywny 5** - rezerwacja musi być potwierdzona,
- **krok 8, dołączony przypadek użycia "Przydziel zlecenie mechanikowi"** - system sprawdza
  dostępność mechanika w dniu realizacji (tam: krok 5 i przepływ alternatywny 5 "mechanik
  nieobecny"),
- **przepływ alternatywny 10** - przebieg nie może być mniejszy niż ostatnio zapisany,
- **krok 11** - dopiero wtedy powstaje zlecenie ze statusem "przyjęte",
- **krok 12** - rezerwacja zostaje oznaczona jako zrealizowana.

Gdy któryś warunek nie jest spełniony, system wraca do formularza i **nic nie może zostać
zapisane** (np. zrealizowana rezerwacja bez zlecenia). Gdyby formularz managera robił to
wszystko sam, musiałby znać pięć klas z dwóch obszarów i sam pilnować kolejności.

## Jak to działa

| Element wzorca | Klasa w kodzie | Co robi |
|---|---|---|
| fasada | `VehicleIntakeFacade` | metoda `createOrder(appointment, mileage, mechanic)` wykonuje kroki 9-12 |
| podsystem | `Appointment`, `Vehicle`, `Mechanic`, `RepairOrder`, `RepairOrderService` | klasy z diagramu klas; fasada woła ich metody i niczego w nich nie zmienia |

Cała metoda fasady:

```java
public RepairOrder createOrder(Appointment appointment, int mileage, Mechanic mechanic) {
    // 1. Sprawdzenia - nic jeszcze nie zostało zmienione
    if (appointment.getStatus() != AppointmentStatus.CONFIRMED) {
        throw new IllegalStateException("Rezerwacja nie została potwierdzona");
    }
    if (!mechanic.isAvailable(appointment.getDateTime().toLocalDate())) {
        throw new IllegalStateException("Mechanik jest nieobecny w dniu realizacji zlecenia");
    }
    // 2. Zmiany - updateMileage sam rzuca wyjątek, gdy przebieg jest mniejszy
    appointment.getVehicle().updateMileage(mileage);

    RepairOrder order = new RepairOrder(appointment, mileage, mechanic);
    orderService.addOrder(order);

    appointment.markCompleted();
    return order;
}
```

**Kolejność ma znaczenie.** Najpierw są wszystkie sprawdzenia, potem zmiany. Pierwsza zmiana to
`updateMileage()`, która sama sprawdza przebieg i rzuca wyjątek, zanim cokolwiek zapisze. Dzięki
temu przy każdym błędzie nic nie zostaje zapisane - tak jak w scenariuszu, gdzie system wraca do
formularza.

Formularz managera (klient fasady) robi tylko:

```java
RepairOrder order = facade.createOrder(appointment, 152300, mechanic);
```

## Skąd się wzięły te klasy

Nic nie zostało wymyślone. `Appointment`, `Vehicle`, `Mechanic`, `RepairOrder`,
`RepairOrderService` i ich metody (`confirm()`, `markCompleted()`, `updateMileage()`,
`isAvailable()`, `addOrder()`, `findOrdersByMechanic()`) są w zespołowym diagramie klas. Nowa jest
tylko klasa `VehicleIntakeFacade`. Klasy podsystemu są w kodzie uproszczone do pól i metod
potrzebnych przy przyjęciu pojazdu.

## Dlaczego to nie jest "zabroniona" Fasada

Wytyczne zabraniają **Fasady do kontroli dostępu dla użytkowników**. Ta Fasada:

- **nie sprawdza, kto jest zalogowany** ani jakie ma uprawnienia (to, że manager jest
  zalogowany, to warunek wstępny przypadku użycia, a nie zadanie fasady),
- **nie blokuje dostępu** do klas podsystemu - rezerwację nadal potwierdza się bezpośrednio
  metodą `confirm()`,
- **porządkuje kroki procesu biznesowego** przyjęcia pojazdu do warsztatu.

Nie dotyczy też bazy danych, interfejsu użytkownika ani opcji "Cofnij zmiany".

## Diagram

Pełny diagram PlantUML (z typami wyliczeniowymi statusów) jest w raporcie. Ten sam diagram w
wersji, którą GitHub pokazuje od razu:

```mermaid
classDiagram
    class VehicleIntakeFacade {
        -orderService : RepairOrderService
        +createOrder(appointment : Appointment, mileage : int, mechanic : Mechanic) RepairOrder
    }
    class Appointment {
        -dateTime : LocalDateTime
        -vehicle : Vehicle
        -status : AppointmentStatus
        +confirm() void
        +markCompleted() void
    }
    class Vehicle {
        -vin : String
        -make : String
        -model : String
        -mileage : int
        +updateMileage(mileage : int) void
    }
    class Mechanic {
        -absences : List~LocalDate~
        +addAbsence(date : LocalDate) void
        +isAvailable(date : LocalDate) boolean
    }
    class RepairOrder {
        -acceptanceDate : LocalDate
        -mileage : int
        -status : RepairOrderStatus
        -appointment : Appointment
        -mechanic : Mechanic
    }
    class RepairOrderService {
        <<interface>>
        +addOrder(order : RepairOrder) void
        +findOrdersByMechanic(mechanic : Mechanic) List~RepairOrder~
    }
    class RepairOrderServiceImpl {
        -orders : List~RepairOrder~
        +addOrder(order : RepairOrder) void
        +findOrdersByMechanic(mechanic : Mechanic) List~RepairOrder~
    }
    VehicleIntakeFacade "1" --> "1" RepairOrderService : zapisuje zlecenia w
    VehicleIntakeFacade ..> Appointment : sprawdza i zamyka
    VehicleIntakeFacade ..> Mechanic : sprawdza dostępność
    VehicleIntakeFacade ..> Vehicle : aktualizuje przebieg
    VehicleIntakeFacade ..> RepairOrder : create
    RepairOrderService <|.. RepairOrderServiceImpl
    RepairOrderServiceImpl "1" --> "0..*" RepairOrder : przechowuje
    Appointment "0..*" --> "1" Vehicle : dotyczy
    RepairOrder "0..1" --> "1" Appointment : powstaje z
    RepairOrder "0..*" --> "1" Mechanic : przydzielone
```

### Strzałki

| Strzałka | Rodzaj | Znaczenie |
|---|---|---|
| fasada ciągła do `RepairOrderService`, "zapisuje zlecenia w" | asocjacja | fasada ma **pole** `orderService` (dostaje je w konstruktorze) |
| fasada przerywana do `Appointment`, `Mechanic`, `Vehicle` | zależność | fasada **używa** tych obiektów w metodzie (dostaje je jako parametry), ale nie trzyma ich w polach |
| fasada przerywana do `RepairOrder`, `<<create>>` | zależność | fasada **tworzy** zlecenie (`new RepairOrder(...)`) |
| przerywana z pustym trójkątem do `RepairOrderService` | realizacja | `RepairOrderServiceImpl` implementuje interfejs rejestru zleceń |
| pozostałe ciągłe strzałki | asocjacje | powiązania klas podsystemu, takie same jak w zespołowym diagramie klas |

**Różnica między linią ciągłą a przerywaną:** ciągła (asocjacja) - klasa ma pole z tym
obiektem; przerywana (zależność) - klasa tylko korzysta z obiektu przez chwilę, np. w parametrze
metody.

### Numerki (liczności)

- **`VehicleIntakeFacade "1" -> "1" RepairOrderService`** - fasada zapisuje zlecenia w dokładnie
  jednym rejestrze zleceń.
- **`RepairOrder "0..1" -> "1" Appointment`** - z jednej rezerwacji powstaje najwyżej jedno
  zlecenie (`0..1`), dlatego po utworzeniu zlecenia rezerwacja jest zamykana.
- **`RepairOrder "0..*" -> "1" Mechanic`** - mechanik może mieć wiele zleceń, a zlecenie jest
  przydzielone jednemu mechanikowi.
- **`Appointment "0..*" -> "1" Vehicle`** - pojazd może mieć wiele rezerwacji.

## Testy

Cztery testy JUnit 5 w klasie `VehicleIntakeFacadeTest` (wszystkie przechodzą). Dane: Volkswagen
Golf z przebiegiem 150 000 km, potwierdzona rezerwacja na 15.12.2026, 9:00.

1. `testCreateOrderFromAppointment` - poprawne przyjęcie: zlecenie ma status `ACCEPTED`, przebieg
   to 152 300 km, rezerwacja ma status `COMPLETED`, a zlecenie jest na liście zleceń mechanika.
2. `testUnconfirmedAppointmentIsRejected` - niepotwierdzona rezerwacja: wyjątek i brak zlecenia;
   po `confirm()` (przepływ alternatywny 5) zlecenie powstaje.
3. `testLowerMileageIsRejected` - przebieg 140 000 km (mniejszy): wyjątek, przebieg dalej
   150 000, rezerwacja dalej `CONFIRMED`, brak zlecenia (przepływ alternatywny 10).
4. `testAbsentMechanicIsRejected` - mechanik nieobecny 15.12.2026: wyjątek i nic nie zostało
   zapisane.

Testy 3 i 4 sprawdzają najważniejszą cechę tej fasady: **przy błędzie nic nie zostaje zapisane
częściowo**.

## Wersja na głos (ok. 30 sekund)

> Przy tworzeniu zlecenia z rezerwacji manager jednym kliknięciem "zapisz" uruchamia operacje na
> pięciu klasach z dwóch obszarów: rezerwacji, pojeździe, mechaniku, zleceniu i rejestrze zleceń.
> Trzeba sprawdzić, czy rezerwacja jest potwierdzona, czy mechanik jest obecny i czy przebieg nie
> jest mniejszy, a dopiero potem zapisać zlecenie i zamknąć rezerwację. Zastosowałem Fasadę:
> VehicleIntakeFacade ma jedną metodę createOrder, która robi to wszystko we właściwej
> kolejności. To nie jest fasada do kontroli dostępu - nie sprawdza użytkownika, tylko porządkuje
> proces biznesowy.

## Możliwe pytania prowadzącego

- **"Czy to nie jest zakazana Fasada?"** Zakazana jest Fasada do kontroli dostępu. Ta nie
  sprawdza, kto jest zalogowany, i nie zabrania używania klas podsystemu. Porządkuje kroki
  procesu przyjęcia pojazdu.
- **"Czym fasada różni się od `RepairOrderService`?"** `RepairOrderService` to jedna z klas
  podsystemu - rejestr zleceń (zapis i wyszukiwanie). Fasada stoi wyżej i koordynuje kilka klas z
  dwóch obszarów, w tym ten rejestr.
- **"Dlaczego najpierw sprawdzenia, a potem zmiany?"** Żeby przy błędzie nic nie zostało zapisane
  częściowo, np. przebieg zmieniony, a zlecenia brak. W scenariuszu system wtedy wraca do
  formularza.
- **"Czym Fasada różni się od Adaptera?"** Adapter zmienia interfejs **jednej** klasy na inny,
  oczekiwany (jak Adapter Kacpra dla systemów dostawców). Fasada daje jeden prosty interfejs do
  **wielu** klas.
- **"Czy fasada nie robi za dużo?"** Robi tylko to, co opisuje jeden przypadek użycia, a całą
  pracę wykonują klasy podsystemu (`updateMileage()`, `isAvailable()`, `addOrder()`,
  `markCompleted()`). Fasada tylko ustala kolejność.
- **"Dlaczego `Appointment`, `Vehicle` i `Mechanic` są zależnością, a `RepairOrderService`
  asocjacją?"** Rejestr zleceń fasada ma w polu przez cały czas. Rezerwację, pojazd i mechanika
  dostaje tylko na czas jednego wywołania `createOrder()`.
