# Singleton - cennik usług (Dawid Woźniak)

Wzorzec w raporcie: [wzorce-manager.html](https://bqcc.github.io/IO-TEST-/wzorce/wzorce-manager.html)

**W skrócie:** Singleton gwarantuje, że cennik usług istnieje w systemie tylko raz, a wszyscy
korzystają z tego samego obiektu.

## Problem

Z cennika usług korzysta wiele miejsc w systemie:

- manager dodaje usługi ("Dodaj usługę do cennika"),
- mechanik wybiera usługi w formularzu naprawy ("Wprowadź wykonaną naprawę"),
- według stawek z cennika liczone są kosztorysy ("Zgłoś dodatkową usterkę") i faktury
  ("Wystaw fakturę").

Warunek końcowy "Dodaj usługę do cennika" mówi, że nowa stawka jest stosowana przy wyliczaniu
kosztorysów i faktur.

Gdyby każdy serwis tworzył własny cennik (`new PriceList()`):

- usługa dodana przez managera nie byłaby widoczna u mechanika,
- kosztorys i faktura za te same prace mogłyby być policzone według różnych stawek.

W warsztacie obowiązuje jeden cennik, więc w systemie też musi być jeden.

## Jak to działa

| Element | Co robi |
|---|---|
| prywatny konstruktor `PriceList()` | nikt spoza klasy nie może napisać `new PriceList()` |
| statyczne pole `instance` | przechowuje jedyny cennik |
| `getInstance()` | przy pierwszym wywołaniu tworzy cennik, przy kolejnych zwraca ten sam |
| `addService(usługa)` | dodaje usługę do cennika (krok 8 scenariusza); zwraca `false`, gdy usługa o tej nazwie już jest (przepływ alternatywny 7) |
| `findService(nazwa)` | szuka usługi po nazwie, bez względu na wielkość liter; zwraca `null`, gdy jej nie ma |
| `getServices()` | zwraca listę usług, np. do formularza naprawy mechanika |

Przykład:

```java
PriceList a = PriceList.getInstance();
PriceList b = PriceList.getInstance();
// a i b to ten sam obiekt
```

Klient Singletona to `BillingServiceImpl`, czyli serwis managera. Jego pole `priceList` jest
ustawiane przez `PriceList.getInstance()`, więc każdy obiekt serwisu korzysta z tego samego
cennika.

## Dlaczego to nie jest "zabroniony" Singleton

Wzorzec nie dotyczy bazy danych ani użytkownika (managera), tylko reguły biznesowej: w
warsztacie obowiązuje jeden cennik z jednolitymi stawkami. To ten sam typ zastosowania co
przykład z punktami lojalnościowymi z materiałów.

## Diagram

![Diagram klas - Singleton](singleton-wozniak.png)

Na diagramie są trzy klasy:

- **`PriceList`** - cennik, czyli Singleton,
- **`ServiceItem`** - jedna usługa w cenniku,
- **`BillingServiceImpl`** - serwis managera, który korzysta z cennika (klient Singletona).

Oznaczenia w klasach:

- podkreślone elementy (`instance`, `getInstance()`) są statyczne, czyli należą do klasy, a
  nie do obiektu,
- `-` oznacza element prywatny (np. konstruktor `-PriceList()`), a `+` publiczny.

### Strzałki

| Strzałka | Rodzaj | Znaczenie |
|---|---|---|
| `PriceList` przerywana do samego siebie, `<<create>>` | zależność | cennik sam tworzy swoją jedyną instancję w `getInstance()`; to znak rozpoznawczy Singletona, tak samo jest w szablonie prowadzącego |
| `PriceList` z pustym rombem do `ServiceItem`, "składa się z" | agregacja | cennik składa się z usług |
| `BillingServiceImpl` ciągła do `PriceList`, "zarządza" | asocjacja | serwis ma pole `priceList`, które wskazuje cennik |

**Dlaczego agregacja (pusty romb), a nie kompozycja (pełny romb)?** Usługa nie jest
"wewnętrzną częścią" cennika, która znika razem z nim. Ten sam obiekt `ServiceItem` jest
używany dalej w naprawach i kosztorysach. Tak samo jest w zespołowym diagramie klas.

### Numerki (liczności)

Liczba przy klasie mówi, ile jej obiektów jest powiązanych z jednym obiektem po drugiej
stronie strzałki: `1` - dokładnie jeden, `0..*` - dowolnie wiele, także zero.

- **`PriceList "1" -> "0..*" ServiceItem`** - jeden cennik ma dowolnie wiele usług, także
  zero, gdy warsztat dopiero zaczyna.
- **`BillingServiceImpl "1" -> "1" PriceList`** - serwis managera zarządza dokładnie jednym
  cennikiem, tak jak w zespołowym diagramie klas. Ponieważ cennik jest Singletonem, ten jeden
  cennik jest zawsze tym samym obiektem dla całego systemu.

## Różnica między klasami

**`ServiceItem`** to jedna usługa, np. "Wymiana oleju, 120 zł, cena stała". Ma nazwę, stawkę
i informację, czy to cena stała, czy stawka za godzinę. Umie policzyć cenę:
`calculatePrice(czasPracy)` zwraca cenę stałą albo stawkę razy czas pracy.

**`PriceList`** to cały cennik, czyli zbiór usług, i jest jeden w systemie.

Porównanie: `ServiceItem` to jedna pozycja w menu, a `PriceList` to całe menu restauracji.
Menu jest jedno, pozycji jest wiele.

**Czy Singleton coś "tworzy"?** Tylko jedną rzecz: samego siebie, i to raz. Usługi
(`ServiceItem`) tworzy manager przez formularz (`new ServiceItem(...)`), a cennik je tylko
przechowuje przez `addService()`.

## Testy

Trzy testy JUnit 5:

1. `testSingletonInstance` - dwa wywołania `getInstance()` zwracają ten sam obiekt, a serwis
   managera korzysta z tego samego cennika.
2. `testServiceAddedByManagerIsVisibleEverywhere` - usługa dodana przez serwis managera jest
   widoczna przez `PriceList.getInstance()`, czyli np. w formularzu mechanika.
3. `testServiceWithExistingNameIsRejected` - drugiej usługi o tej samej nazwie (także pisanej
   innymi literami) nie da się dodać, a w cenniku zostaje pierwsza stawka.

Cennik jest wspólny dla wszystkich testów, dlatego każdy test używa innych nazw usług.

## Wersja na głos (ok. 30 sekund)

> Cennik usług jest używany przez managera, mechanika, kosztorysy i faktury, a w warsztacie
> obowiązuje tylko jeden. Gdyby każdy tworzył własny cennik, usługa dodana przez managera nie
> byłaby widoczna u mechanika, a faktura mogłaby mieć inne stawki niż kosztorys. Dlatego
> PriceList jest Singletonem: ma prywatny konstruktor, a jedyny obiekt zwraca getInstance().
> Na diagramie strzałka create do samego siebie pokazuje, że cennik sam tworzy swoją
> instancję.

## Możliwe pytania prowadzącego

- **"Czy to nie jest baza danych jako Singleton?"** Nie. Chodzi o zasadę biznesową "jeden
  cennik w warsztacie", a nie o przechowywanie danych.
- **"A co z wieloma wątkami?"** Zastosowano podstawową implementację z materiałów. Serwer
  systemu obsługuje wielu użytkowników naraz, więc w pełnej implementacji `getInstance()`
  należałoby zabezpieczyć synchronizacją z podwójnym sprawdzeniem i słowem `volatile`. Bez
  tego dwa wątki wywołujące `getInstance()` w tej samej chwili mogłyby utworzyć dwa cenniki.
- **"Czemu `findService` zwraca `null`?"** Tak jest w diagramie klas: metoda zwraca
  `ServiceItem`, a brak usługi oznacza `null`. Dzięki temu `addService()` może sprawdzić, czy
  usługa o tej nazwie już istnieje.
