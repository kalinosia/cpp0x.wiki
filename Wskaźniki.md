## Co to jest i odczytywanie

Wskaźnik jest zmienną, która przechowuje adres innej zmiennej.

```
int * wskaznikInt1 = 0;
int * wskaznikInt2 = NULL;
int * wskaznikInt3 = nullptr; // C++11
```
> Powyższy fragment tworzy 3 wskaźniki na int, wszystkie zainicjalizowane zerem. Zero oznacza, że wskaźnik jest pusty. Pusty wskaźnik nie wskazuje na żadną lokalizację, w przeciwieństwie do wskaźnika niezainicjalizowanego - ten może wskazywać na przypadkową lokalizację i tego należy unikać, bo nie da się rozróżnić takiego wskaźnika od poprawnego.
---

`int * wskaznik, zmienna;`

**W powyższym kodzie, tylko wskaznik jest typu int*, zmienna to już zwykły int. Dzieje się tak dlatego, że gwiazdka jest tak naprawdę związana z nazwą zmiennej, a nie nazwą typu. Jeśli chcesz utworzyć kilka wskaźników za jednym zamachem, musisz napisać gwiazdkę przed każdą nazwą, która ma być wskaźnikiem:*

`int * wskaznik1, * wskaznik2;`

---
```
int zmienna = 123;
int * wskaznik = & zmienna;
int tablica[ 2 ] = { 10, 20 };

std::cout << "Wartosc: " << zmienna << " lub przez wskaźnik: "<<*wskaznik<< ", Adres: " << wskaznik << ", Adres wskaznika: " << & wskaznik << std::endl;
std::cout << & tablica[ 0 ] << '\n' << & tablica[ 1 ] << std::endl;
```
OUTPUT:

```
Wartosc: 123 lub przez wskaźnik: 123, Adres: 0x72fe3c, Adres wskaznika: 0x72fe30
0x72fe20
0x72fe24
```
> tego wyjścia można wyczytać jeszcze kilka ciekawostek: int ma na tej maszynie 4 bajty, widać to po tym, że tyle właśnie miejsca mieści się między adresami pierwszego i drugiego elementu tablicy. Trzeci element tablicy byłby pod adresem 0x72fe28.
Z *wskaznik można zrobić wszystko to, co można zrobić ze zmienną zmienna i można ich używać zamiennie. Można powiedzieć, że jedno jest aliasem drugiego:
```
zmienna = 42;
* wskaznik = 357;
```
Zmienna = 357.

---

## Arytmetyka na wskaźnikach TABLICE
```
int tablica[ 2 ] = { 1, 2 };

std::cout << & tablica[ 0 ] << std::endl;
std::cout << & tablica[ 0 ] + 1 << std::endl;
```
```
0x72fe40
0x72fe44
```
> "Powiększ o 1 element", nie "Powiększ o 1 bajt." Dodatkowo tablica, chociaż nie jest wskaźnikiem na swój pierwszy element, jest konwertowalna na taki wskaźnik, więc powyższy program możemy zapisać krócej:
```
int tablica[ 2 ] = { 1, 2 };

std::cout << tablica << std::endl;
std::cout << tablica + 1 << std::endl;
```

**Zapisy równoważne:**
```
std::cout << tablica[ 1 ] << std::endl;
std::cout << *( tablica + 1 ) << std::endl;
```

> Odejmowanie wskaźników ma sens tylko wtedy, gdy oba wskazują na elementy jednej tablicy. W przeciwnym razie, wynik nie musi mieć sensu nawet matematycznie!

---

## Wskaźniki char*, const char*

```
char tab[ 10 ] = { 'a', 's', 'd', 0 };

std::cout << tab << std::endl;
```
> Nie jest to wymuszone, możesz mieć tablicę znaków bez zera na końcu i operować wskaźnikami na taką tablicę, ale musisz uważać, czy nie przekazujesz wskaźnika gdzieś, gdzie taki format danych jest oczekiwany. Przede wszystkim uważaj, gdy przekazujesz gdzieś wskaźnik, ale nie podajesz rozmiaru tablicy. Być może ta funkcja/itp sama będzie chciała ten rozmiar określić szukając zera na końcu danych i wyjdzie poza zakres tablicy, jeśli tego zera tam nie będzie.

**const w przypadku zwykłej zmiennej jest proste - tej zmiennej nie można zmieniać. Na taką zmienną można utworzyć wskaźnik, wskaźnik na stałą: `const int stala = 123;  const int * wskaznikNaStala = & stala;`**

```
const int * p1; // Wskaźnik na stałą, bo const jest po stronie typu wskazywanego (const int)
int * const p2; // Stały wskaźnik, bo const jest po stronie wskaźnika
const int * const p3; // Stały wskaźnik na stałą, bo const jest wszędzie :)
```
>Czasem można spotkać const zamienione z typem. Te zapisy są parami równoważne:
```C/C++
const int s1 = 1;
int const s2 = 1;

const int * p1;
int const * p2;
```
_Co w przypadku większej ilości gwiazdek?
C/C++
`int * const ** const * potwor;`
Przez to że T* to "wskaźnik na T" dla dowolnego T, gwiazdki zdejmujemy od prawej i od prawej całość trzeba czytać:
Wskaźnik na (int*const**const) stały wskaźnik na (int*const*) wskaźnik na (int*const) stały wskaźnik na int. Uf.._
