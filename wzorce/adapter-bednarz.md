# Adapter - wysyłanie zamówień do systemów dostawców (Kacper Bednarz)

Wzorzec w raporcie: [wzorce-magazynier.html](https://bqcc.github.io/IO-TEST-/wzorce/wzorce-magazynier.html)
(sekcja "Adapter", pod Metodą fabrykującą) oraz [raport.html](https://bqcc.github.io/IO-TEST-/raport.html),
artykuł "Wzorce projektowe".

**W skrócie:** Adapter pozwala wysłać zamówienie do każdego dostawcy **tą samą metodą**
`sendOrder()`, chociaż każdy dostawca ma własny, inny system zamówień. Adapter "tłumaczy" nasze
wywołanie na język danego dostawcy, a jego odpowiedź na `true` albo `false`.

## Najpierw: co to jest wzorzec strukturalny

Wzorce kreacyjne (np. Metoda fabrykująca, która była wcześniej) mówią, **jak tworzyć obiekty**.
Wzorce strukturalne mówią, **jak łączyć klasy i obiekty, żeby razem współpracowały**. Adapter
jest wzorcem strukturalnym, bo łączy dwie klasy, które "nie pasują" do siebie.

## Co to jest Adapter - wersja "na chłopski rozum"

Jedziesz do Anglii z ładowarką z polską wtyczką. Angielskie gniazdko ma inny kształt, więc
kupujesz przejściówkę. Nie przerabiasz ładowarki ani gniazdka - przejściówka z jednej strony
pasuje do twojej wtyczki, a z drugiej do gniazdka.

W programowaniu:

- **interfejs docelowy** (target) - to, czego oczekuje nasz system ("polska wtyczka"),
- **klasa adaptowana** (adaptee) - istniejąca klasa z innym interfejsem, której **nie możemy
  zmienić** ("angielskie gniazdko"),
- **adapter** - klasa, która implementuje interfejs docelowy i w środku woła klasę adaptowaną
  ("przejściówka"),
- **klient** - klasa, która korzysta z interfejsu docelowego i nie wie, że w środku jest adapter.

## Problem

Przypadek użycia magazyniera **"Zamów części u dostawcy"**:

- **krok 8** - system zapisuje zamówienie u dostawcy ze statusem "wysłane",
- **krok 9** - system wysyła zamówienie do dostawcy,
- **przepływ alternatywny 9** - wysłanie się nie powiodło, więc zamówienie jest zapisywane do
  ponownej wysyłki (status `TO_RESEND`).

W słowniku pojęć dostawca to **zewnętrzna firma**. Zamówienie trafia więc do **jej własnego
systemu zamówień**, którego nie możemy zmienić. Każdy dostawca ma inny system:

| Dostawca | Jak przyjmuje zamówienie | Co odpowiada |
|---|---|---|
| hurtownia (`WholesalerApi`) | jeden tekst `"numer katalogowy;ilość"`, np. `"KL-10;20"` | numer zamówienia albo `-1`, gdy nie przyjęła |
| producent (`ManufacturerApi`) | numer części i ilość **jako tekst**, np. `("KL-10", "50")` | słowo `"PRZYJETE"` albo `"ODRZUCONE"` |

A metoda `SupplierOrder.send()` z diagramu klas ma tylko zwrócić `boolean`: udało się albo nie.
Gdyby `send()` znała szczegóły każdego systemu, miałaby osobny kod dla każdego dostawcy, a
każdy nowy dostawca wymagałby jej zmiany.

## Jak to działa

| Element wzorca | Klasa w kodzie | Co robi |
|---|---|---|
| interfejs docelowy | `SupplierSystem` | jedna metoda `sendOrder(catalogNumber, quantity)`, zwraca `true`, gdy dostawca przyjął zamówienie |
| klasy adaptowane | `WholesalerApi`, `ManufacturerApi` | systemy zamówień dostawców; w kodzie są **symulacją**, a pole `online` pozwala sprawdzić sytuację, gdy system dostawcy nie działa |
| adaptery | `WholesalerAdapter`, `ManufacturerAdapter` | implementują `SupplierSystem`, w środku wołają system dostawcy i tłumaczą dane w obie strony |
| klient | `SupplierOrder` | `send()` używa tylko `SupplierSystem` i ustawia status `SENT` albo `TO_RESEND` |
| (powiązanie) | `Supplier` | dostawca dostaje nowe pole `system` - system zamówień tego dostawcy |

Adapter hurtowni - tłumaczy w obie strony:

```java
public boolean sendOrder(String catalogNumber, int quantity) {
    // nasz format -> format hurtowni
    String orderLine = catalogNumber + ";" + quantity;
    int orderNumber = wholesalerApi.placeOrder(orderLine);
    // odpowiedź hurtowni -> nasz format
    return orderNumber != -1;
}
```

Adapter producenta - to samo, ale dla innego systemu:

```java
public boolean sendOrder(String catalogNumber, int quantity) {
    String answer = manufacturerApi.submitOrder(catalogNumber, String.valueOf(quantity));
    return answer.equals("PRZYJETE");
}
```

Klient, czyli zamówienie. Nie ma tu ani słowa o hurtowni czy producencie:

```java
public boolean send() {
    boolean sent = supplier.getSystem().sendOrder(part.getCatalogNumber(), quantity);
    if (sent) {
        status = SupplierOrderStatus.SENT;
    } else {
        // przepływ alternatywny 9
        status = SupplierOrderStatus.TO_RESEND;
    }
    return sent;
}
```

Jak to się składa w całość (z testów):

```java
WholesalerApi wholesalerApi = new WholesalerApi(true);
Supplier wholesaler = new Supplier("Hurtownia części", new WholesalerAdapter(wholesalerApi));
SupplierOrder order = new SupplierOrder(wholesaler, brakePads, 20);
order.send();   // hurtownia dostaje "KL-10;20"
```

To jest **adapter obiektowy**: adapter trzyma obiekt systemu dostawcy w polu i woła jego metody
(tak jak w przykładzie z materiałów).

## Skąd się wzięły te klasy

- `Supplier`, `SupplierOrder`, `SparePart`, `SupplierOrderStatus` - z zespołowego diagramu klas
  (obszar magazyniera). Metoda `send(): boolean` i status `TO_RESEND` też już tam są.
- Nowe są: interfejs `SupplierSystem`, dwa adaptery, dwie klasy symulujące systemy dostawców i
  pole `system` w klasie `Supplier`.

Uproszczenia: `Supplier`, `SupplierOrder` i `SparePart` mają tylko pola potrzebne do wysłania
zamówienia. Formaty hurtowni i producenta to przykładowe systemy dostawców - w kodzie zastępują
prawdziwe systemy zewnętrznych firm.

## Dlaczego to nie jest "zabroniony" wzorzec

Wytyczne zabraniają wzorców dotyczących bazy danych, uprawnień, interfejsu użytkownika i opcji
"Cofnij zmiany". Ten Adapter nie dotyczy żadnej z tych rzeczy. Realizuje kroki procesu
biznesowego **zamawiania części u dostawcy**: wysłanie zamówienia (krok 9) i oznaczenie go do
ponownej wysyłki, gdy się nie udało (przepływ alternatywny 9). Dostawca to pojęcie ze słownika,
a nie element techniczny.

## Diagram

Pełny diagram PlantUML jest w raporcie. Ten sam diagram w wersji, którą GitHub pokazuje od razu:

```mermaid
classDiagram
    class SupplierSystem {
        <<interface>>
        +sendOrder(catalogNumber : String, quantity : int) boolean
    }
    class WholesalerAdapter {
        -wholesalerApi : WholesalerApi
        +sendOrder(catalogNumber : String, quantity : int) boolean
    }
    class ManufacturerAdapter {
        -manufacturerApi : ManufacturerApi
        +sendOrder(catalogNumber : String, quantity : int) boolean
    }
    class WholesalerApi {
        -online : boolean
        -lastOrderNumber : int
        -lastOrderLine : String
        +placeOrder(orderLine : String) int
        +setOnline(online : boolean) void
    }
    class ManufacturerApi {
        -online : boolean
        -lastOrder : String
        +submitOrder(partNumber : String, pieces : String) String
    }
    class Supplier {
        -name : String
        -system : SupplierSystem
        +getSystem() SupplierSystem
    }
    class SupplierOrder {
        -supplier : Supplier
        -part : SparePart
        -quantity : int
        -status : SupplierOrderStatus
        +send() boolean
    }
    class SparePart {
        -catalogNumber : String
        -name : String
    }
    class SupplierOrderStatus {
        <<enumeration>>
        SENT
        TO_RESEND
        PARTIALLY_COMPLETED
        COMPLETED
    }
    SupplierSystem <|.. WholesalerAdapter
    SupplierSystem <|.. ManufacturerAdapter
    WholesalerAdapter "1" --> "1" WholesalerApi : adaptuje
    ManufacturerAdapter "1" --> "1" ManufacturerApi : adaptuje
    Supplier "1" --> "1" SupplierSystem : zamawia przez
    SupplierOrder "0..*" --> "1" Supplier : składane u
    SupplierOrder "0..*" --> "1" SparePart : dotyczy
    SupplierOrder --> "1" SupplierOrderStatus : ma
```

### Strzałki

| Strzałka | Rodzaj | Znaczenie |
|---|---|---|
| przerywana z pustym trójkątem do `SupplierSystem` | realizacja (implementacja interfejsu) | oba adaptery implementują interfejs docelowy |
| adapter ciągła do `...Api`, "adaptuje" | asocjacja | adapter ma pole z systemem dostawcy (adapter obiektowy) |
| `Supplier` ciągła do `SupplierSystem`, "zamawia przez" | asocjacja | dostawca zna swój system **przez interfejs**, a nie konkretny adapter |
| `SupplierOrder` ciągła do `Supplier` i `SparePart` | asocjacja | zamówienie jest składane u dostawcy i dotyczy części (jak w diagramie klas) |

**Najważniejsze:** nie ma strzałki z `SupplierOrder` do żadnego adaptera ani systemu dostawcy.
Zamówienie zna tylko `Supplier`, a ten tylko interfejs `SupplierSystem`.

### Numerki (liczności)

- **adapter `"1" -> "1"` system dostawcy** - każdy adapter opakowuje dokładnie jeden system.
- **`Supplier "1" -> "1" SupplierSystem`** - dostawca ma jeden system zamówień.
- **`SupplierOrder "0..*" -> "1" Supplier`** - u jednego dostawcy może być wiele zamówień, a
  zamówienie jest złożone u dokładnie jednego (tak jak w diagramie klas).

## Testy

Cztery testy JUnit 5 w klasie `SupplierAdapterTest` (wszystkie przechodzą):

1. `testOrderIsSentToWholesaler` - zamówienie 20 klocków KL-10 trafia do hurtowni jako
   `"KL-10;20"`, status `SENT`.
2. `testOrderIsSentToManufacturer` - zamówienie 50 klocków trafia do producenta (`"KL-10 x 50"`),
   status `SENT`.
3. `testRejectedOrderIsMarkedToResend` - system producenta nie działa, `send()` zwraca `false`,
   status `TO_RESEND` (przepływ alternatywny 9).
4. `testOrderCanBeResent` - hurtownia nie działa (`TO_RESEND`), potem znów działa
   (`setOnline(true)`), ponowne `send()` się udaje i status wraca na `SENT`.

Testy 1 i 2 pokazują istotę wzorca: **ta sama** klasa `SupplierOrder` i **ta sama** metoda
`send()` działają z dwoma zupełnie różnymi systemami.

## Wersja na głos (ok. 30 sekund)

> Magazynier zamawia brakujące części u dostawcy, a system wysyła zamówienie do dostawcy. Dostawca
> to zewnętrzna firma z własnym systemem zamówień i każdy taki system ma inny interfejs: hurtownia
> chce tekstu "numer;ilość" i zwraca numer zamówienia, producent odpowiada słowem PRZYJETE albo
> ODRZUCONE. Zastosowałem Adapter: interfejs SupplierSystem ma jedną metodę sendOrder, a dla
> każdego systemu jest adapter, który tłumaczy wywołanie i odpowiedź. Zamówienie korzysta tylko
> z interfejsu i ustawia status wysłane albo do ponownej wysyłki. Nowy dostawca to tylko nowy
> adapter.

## Możliwe pytania prowadzącego

- **"Czy to nie jest aspekt techniczny?"** Wytyczne wymieniają jako techniczne bazę danych,
  uprawnienia i interfejs użytkownika. Tu chodzi o krok procesu biznesowego - wysłanie zamówienia
  do dostawcy i obsługę nieudanej wysyłki (`TO_RESEND`) - opisany w scenariuszu.
- **"Adapter obiektowy czy klasowy?"** Obiektowy: adapter ma pole z obiektem systemu dostawcy.
  Adapter klasowy dziedziczyłby po klasie adaptowanej. W Javie można dziedziczyć tylko po jednej
  klasie, więc wersja obiektowa jest prostsza i elastyczniejsza.
- **"Czym Adapter różni się od Fasady?"** Adapter zmienia interfejs **jednej** klasy na taki,
  jakiego oczekujemy. Fasada daje jeden prosty interfejs do **wielu** klas (jak Fasada Dawida
  przy przyjęciu pojazdu).
- **"Skąd te formaty hurtowni i producenta?"** To symulacja systemów zewnętrznych firm. W
  prawdziwym systemie byłyby to ich interfejsy; w kodzie zastępujemy je prostymi klasami, żeby
  dało się to przetestować.
- **"Dlaczego konstruktor `SupplierOrder` ustawia `SENT` jeszcze przed wysłaniem?"** Tak jest w
  scenariuszu: krok 8 zapisuje zamówienie ze statusem "wysłane", a krok 9 je wysyła. Gdy wysłanie
  się nie uda, status zmienia się na `TO_RESEND`.
- **"Jak dodać nowego dostawcę z innym systemem?"** Napisać nowy adapter implementujący
  `SupplierSystem`. Klasy `SupplierOrder` nie trzeba zmieniać.
