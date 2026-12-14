# Pyłek - usługi z cennika w naprawach (Łukasz Bera)

Wzorzec w raporcie: [wzorce-mechanik.html](https://bqcc.github.io/IO-TEST-/wzorce/wzorce-mechanik.html)
(sekcja "Pyłek", pod Budowniczym) oraz [raport.html](https://bqcc.github.io/IO-TEST-/raport.html),
artykuł "Wzorce projektowe".

**W skrócie:** Pyłek (ang. *Flyweight*) sprawia, że wiele napraw korzysta z **jednego wspólnego
obiektu usługi** z cennika, zamiast trzymać każda własną kopię. Naprawa przechowuje tylko to, co
jest jej własne: opis czynności i czas pracy.

## Najpierw: co to jest wzorzec strukturalny

Wzorce kreacyjne (np. Budowniczy, który był wcześniej) mówią, **jak tworzyć obiekty**. Wzorce
strukturalne mówią, **jak łączyć klasy i obiekty w większe całości**. Pyłek jest wzorcem
strukturalnym, bo mówi, jak ułożyć obiekty, żeby wiele z nich dzieliło jeden wspólny obiekt.

## Co to jest Pyłek - wersja "na chłopski rozum"

Na ścianie warsztatu wisi cennik: "Diagnostyka zawieszenia - 120 zł/h". Mechanik, wypełniając
kartę naprawy, nie przepisuje całego cennika. Pisze tylko: "usługa: Diagnostyka zawieszenia,
czas: 2 h, opis: pełna diagnostyka". Cennik jest jeden i wszystkie karty na niego wskazują.

To jest Pyłek:

- **stan wewnętrzny** - dane wspólne, takie same dla każdego użycia (nazwa usługi, stawka, czy
  cena stała). Są zapisane **raz**, w obiekcie pyłka,
- **stan zewnętrzny** - dane inne przy każdym użyciu (opis czynności, czas pracy). Trzyma je
  obiekt, który korzysta z pyłka, i **przekazuje je jako parametr** do metody pyłka.

Angielska nazwa *flyweight* to najlżejsza kategoria wagowa w boksie, a polski "pyłek" też
oznacza coś bardzo lekkiego. Chodzi o to, że obiekt korzystający z pyłka jest "lekki": nie nosi
ze sobą wspólnych danych.

## Problem

Przypadek użycia mechanika **"Wprowadź wykonaną naprawę"**:

- **krok 6** - system wyświetla formularz z listą usług z cennika,
- **krok 7** - mechanik wybiera rodzaj usługi, wpisuje opis czynności i czas pracy,
- **krok 11** - system przelicza koszt zlecenia na podstawie cennika usług.

Tak samo w "Zgłoś dodatkową usterkę" mechanik wybiera do kosztorysu usługi z cennika.

Naprawy zapisuje się w każdym zleceniu, więc z czasem w systemie są ich **tysiące**, a cennik ma
**kilkadziesiąt** usług. Wiele napraw dotyczy tej samej usługi, np. "Wymiana oleju".

Gdyby każda naprawa miała własną kopię usługi:

- te same dane (nazwa, stawka, cena stała) byłyby powielone w tysiącach obiektów,
- naprawa byłaby wyceniana według **swojej kopii**, a nie według usługi zapisanej w cenniku.

## Jak to działa

| Element wzorca | Klasa w kodzie | Co robi |
|---|---|---|
| pyłek | `ServiceItem` | trzyma stan wewnętrzny (`name`, `rate`, `fixedPrice`) w polach `final`; `calculatePrice(workTime)` dostaje czas pracy jako parametr |
| kontekst (korzysta z pyłka) | `Repair` | trzyma stan zewnętrzny (`description`, `workTime`) i tylko **odwołanie** do usługi; `calculateCost()` woła `service.calculatePrice(workTime)` |
| fabryka pyłków (pula) | `PriceList` | `findService(nazwa)` zwraca **istniejący** wspólny obiekt usługi; `addService()` nie przyjmie drugiej usługi o tej samej nazwie |

Podział danych na przykładzie z testów:

| Stan | Gdzie jest | Przykład |
|---|---|---|
| wewnętrzny (wspólny) | `ServiceItem` | "Diagnostyka zawieszenia", 120 zł, stawka za godzinę |
| zewnętrzny (naprawa 1) | `Repair` | "Sprawdzenie przedniego zawieszenia", 0,5 h → 60 zł |
| zewnętrzny (naprawa 2) | `Repair` | "Pełna diagnostyka zawieszenia", 2 h → 240 zł |

Obie naprawy wskazują **ten sam** obiekt `ServiceItem`, a mają różne koszty, bo różny jest czas
pracy.

Najważniejsze kawałki kodu:

```java
// Pyłek - pola final, bo obiekt jest współdzielony
public class ServiceItem {
    private final String name;
    private final double rate;
    private final boolean fixedPrice;

    // Stan zewnętrzny (czas pracy) przychodzi jako parametr
    public double calculatePrice(double workTime) {
        if (fixedPrice) {
            return rate;
        }
        return rate * workTime;
    }
}

// Kontekst - trzyma swoje dane i tylko odwołanie do usługi
public class Repair {
    private ServiceItem service;
    private String description;
    private double workTime;

    public double calculateCost() {
        return service.calculatePrice(workTime);
    }
}
```

A tak mechanik "tworzy" naprawę - usługę **bierze z cennika**, nie robi `new ServiceItem(...)`:

```java
ServiceItem diagnostics = PriceList.getInstance().findService("Diagnostyka zawieszenia");
Repair repair = new Repair(diagnostics, "Pełna diagnostyka zawieszenia", 2.0);
```

**Dlaczego pola są `final`?** Jeden obiekt usługi jest używany przez tysiące napraw. Gdyby jedna
naprawa mogła go zmienić, zmieniłaby cenę wszystkim pozostałym. `final` pilnuje, żeby po
utworzeniu usługi nikt jej nie zmienił.

**Dlaczego fabryka nie tworzy usługi, gdy jej nie ma?** W klasycznym Pyłku fabryka tworzy
brakujący obiekt. U nas usługi do cennika dodaje tylko manager ("Dodaj usługę do cennika"), a
mechanik wybiera z listy już istniejących (krok 6-7). Dlatego `findService()` zwraca `null`, gdy
usługi nie ma, a za tworzenie odpowiada `addService()`.

## Skąd się wzięły te klasy

Nic nie zostało wymyślone. Taką strukturę pokazuje już zespołowy diagram klas:

- asocjacja **"według usługi"** między `Repair` a `ServiceItem` ma liczności `0..*` do `1`,
  czyli wiele napraw wskazuje jedną usługę,
- z tych samych obiektów usług korzystają kosztorysy (asocjacja "wycenia"),
- `ServiceItem.calculatePrice(workTime)` już w diagramie klas dostaje czas pracy jako parametr,
- `PriceList` to Singleton Dawida - pula pyłków musi być jedna, dlatego fabryka pyłków często
  jest Singletonem.

Uproszczenia: `ServiceItem` ma w kodzie tylko nazwę, stawkę i cenę stałą (w pełnej klasie
stanem wewnętrznym są też opis usługi, szacowany czas i data obowiązywania stawki - wszystkie
są wspólne dla każdej naprawy). `Repair` jest uproszczony do robocizny, bez użytych części.

## Dlaczego to nie jest "zabroniony" wzorzec

Wytyczne zabraniają wzorców dotyczących bazy danych, uprawnień, interfejsu użytkownika i opcji
"Cofnij zmiany". Ten Pyłek **nie mówi, jak dane są zapisane w bazie**. Mówi o obiektach w
logice systemu i realizuje regułę biznesową: **naprawa jest wyceniana według usługi z cennika**,
a każda usługa istnieje w systemie raz (przepływ alternatywny 7 "Dodaj usługę do cennika":
usługa o tej nazwie już istnieje).

## Diagram

Pełny diagram PlantUML (z notatkami "stan wewnętrzny" i "stan zewnętrzny") jest w raporcie. Ten
sam diagram w wersji, którą GitHub pokazuje od razu:

```mermaid
classDiagram
    class PriceList {
        -instance : PriceList$
        -services : List~ServiceItem~
        -PriceList()
        +getInstance() PriceList$
        +addService(service : ServiceItem) boolean
        +findService(name : String) ServiceItem
    }
    class ServiceItem {
        -name : String
        -rate : double
        -fixedPrice : boolean
        +calculatePrice(workTime : double) double
        +getName() String
    }
    class Repair {
        -service : ServiceItem
        -description : String
        -workTime : double
        +calculateCost() double
        +getService() ServiceItem
    }
    PriceList "1" o-- "0..*" ServiceItem : pula usług
    Repair "0..*" --> "1" ServiceItem : według usługi
```

- `ServiceItem` - **pyłek** (stan wewnętrzny, wspólny dla wszystkich napraw),
- `Repair` - **kontekst** (stan zewnętrzny: opis czynności, czas pracy),
- `PriceList` - **fabryka pyłków** (pula usług); `instance` i `getInstance()` są statyczne
  (Singleton), w diagramie PlantUML w raporcie są podkreślone.

### Strzałki

| Strzałka | Rodzaj | Znaczenie |
|---|---|---|
| `PriceList` z pustym rombem do `ServiceItem`, "pula usług" | agregacja | cennik przechowuje usługi i je wydaje |
| `Repair` ciągła do `ServiceItem`, "według usługi" | asocjacja | naprawa ma pole `service`, które wskazuje wspólną usługę |

**Dlaczego agregacja (pusty romb), a nie kompozycja?** Usługa nie należy tylko do cennika: ten
sam obiekt jest używany dalej w naprawach i kosztorysach. Tak samo jest w zespołowym diagramie
klas.

### Numerki (liczności)

- **`Repair "0..*" -> "1" ServiceItem`** - **najważniejsze dla Pyłka**: wiele napraw wskazuje
  jedną usługę. Strona `0..*` oznacza, że usługa może nie mieć jeszcze żadnej naprawy.
- **`PriceList "1" -> "0..*" ServiceItem`** - jeden cennik ma dowolnie wiele usług.

## Testy

Cztery testy JUnit 5 w klasie `ServiceItemFlyweightTest` (wszystkie przechodzą):

1. `testRepairsShareOneServiceObject` - dwie naprawy z usługą "Wymiana świec zapłonowych" (raz
   wpisaną małą literą) wskazują **ten sam** obiekt (`assertSame`), ale mają różne opisy.
2. `testWorkTimeIsTakenFromRepair` - ta sama usługa 120 zł/h: 0,5 h → 60 zł, 2 h → 240 zł.
3. `testFixedPriceDoesNotDependOnWorkTime` - usługa z ceną stałą 100 zł kosztuje 100 zł
   niezależnie od czasu pracy.
4. `testServiceWithSameNameIsNotCreatedTwice` - drugiej usługi "Ustawienie zbieżności" nie da
   się dodać, a cennik dalej wydaje pierwszy obiekt.

Cennik jest Singletonem, więc jest wspólny dla wszystkich testów. Dlatego każdy test używa innej
nazwy usługi.

`assertSame` sprawdza, czy to **ten sam obiekt** w pamięci (porównanie `==`), a nie tylko, czy
obiekty są "takie same" w treści. To jest właściwy test Pyłka.

## Wersja na głos (ok. 30 sekund)

> Mechanik w formularzu naprawy wybiera usługę z cennika i wpisuje opis oraz czas pracy, a system
> liczy koszt według cennika. Napraw są tysiące, usług kilkadziesiąt. Zastosowałem Pyłek: usługa
> z cennika, ServiceItem, jest wspólnym obiektem i ma tylko stan wewnętrzny - nazwę, stawkę i
> cenę stałą, w polach final. Naprawa trzyma stan zewnętrzny - opis i czas pracy - i przekazuje
> czas do calculatePrice. Fabryką pyłków jest cennik, który zwraca istniejącą usługę i nie
> pozwala dodać drugiej o tej samej nazwie.

## Możliwe pytania prowadzącego

- **"Czym Pyłek różni się od Singletona?"** Singleton to **jeden obiekt danej klasy** w całym
  systemie (cennik). Pyłek to **wiele obiektów** (po jednym na każdą usługę), z których każdy
  jest współdzielony przez wiele innych obiektów (napraw).
- **"Czym różni się od Prototypu?"** Prototyp **kopiuje** obiekt (`clone()`). Pyłek robi
  odwrotnie: **unika kopii** i daje wszystkim ten sam obiekt.
- **"Czy to nie jest cache albo organizacja bazy danych?"** Nie. Wzorzec nic nie mówi o tym, jak
  dane leżą w bazie. Chodzi o to, że naprawa w logice systemu wskazuje usługę z cennika, a nie
  jej kopię, więc jest wyceniana według cennika.
- **"A jeśli manager zmieni stawkę?"** W scenariuszach nie ma przypadku użycia zmiany usługi:
  jest tylko "Dodaj usługę do cennika", a usługa o istniejącej nazwie jest odrzucana (przepływ
  alternatywny 7). Usługa po dodaniu się nie zmienia, dlatego pola `final` pasują do projektu.
- **"Gdzie jest oszczędność?"** Wspólne dane usługi są w pamięci raz, a nie w każdej z tysięcy
  napraw. Ważniejsze jest jednak to, że jest jedno źródło stawki: wszystkie naprawy liczą koszt
  według tej samej usługi z cennika.
- **"Czemu `findService` porównuje nazwy bez wielkości liter?"** Żeby "Wymiana oleju" i "wymiana
  oleju" nie były dwiema różnymi usługami - wtedy pyłek przestałby być jeden.
