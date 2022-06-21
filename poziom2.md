### [15. Pętla do ... while](https://cpp0x.pl/kursy/18) 
>Omówienie pojęcia czym jest pętla, podkreślenie jej znaczenia oraz omówienie pętli do ... while.

```c++
#include <iostream>
int main()
{
    int ile = 4;
    do
    {
        std::cout << "Napis" << std::endl;
        ile--;
    } while( ile > 0 );
   
    return 0;
}
```
### [16. Pseudolosowe liczby całkowite](https://cpp0x.pl/kursy/290) 
> W lekcji omówiono w jaki sposób generuje się losowe liczby całkowite.

**Zapamiętaj!
C/C++
`srand( time( NULL ) );`
Powyższą linijkę należy wywołać tylko raz na samym początku programu i od tego momentu możemy cieszyć się pseudolosowością liczb całkowitych w naszym programie.**

`int wylosowana_liczba =( std::rand() % ile_liczb_w_przedziale ) + startowa_liczba;`

```c++
#include <iostream>
#include <cstdlib>
#include <ctime>
int main()
{
    srand( time( NULL ) );
    std::cout << "Wylosowanie pierwsze: " <<(( std::rand() % 50 ) + 7 ) << std::endl;
    int liczba =( std::rand() % 50 ) + 7;
    std::cout << "Wylosowanie drugie: " << liczba << std::endl;
    liczba =( std::rand() % 50 ) + 7;
    std::cout << "Wylosowanie trzecie: " << liczba << std::endl;
    return 0;
}
```
### [17. Funkcje - pierwsze starcie](https://cpp0x.pl/kursy/291) 
> Co to są funkcje i jak się z nich korzysta.

```
typ_zwracanej_wartosci nazwa_funkcji( typ_argumentu_1 nazwa_argumentu_1 /*,...*/, typ_argumentu_n nazwa_argumentu_n )
{
    return zwracana_wartosc;
}
```
**Każda funkcja posiada trzy własności:**

*    _zwraca dane (lub nie jeśli tego nie chcemy);_
*    _posiada swoją nazwę;_
*    _może posiadać dowolną liczbę argumentów wejściowych (lub może nie mieć żadnego, jeśli tego nie chcemy)._

**Zmienne wewnątrz funkcji, czyli zasięg widzenia zmiennych - Zmienne, które zostały utworzone w funkcji są zmiennymi tymczasowymi.**

### [18. Tablice jednowymiarowe](https://cpp0x.pl/kursy/292) 
> Jednowymiarowe tablice zmiennych.

Tworzenie: 
`typ_zmiennej nazwa_zmiennej[ liczba_elementow ];`

**Uwaga!**
**Tworząc tablicę za pomocą powyższego zapisu należy pamiętać, że liczba_elementow musi być wartością stałą, która będzie znana w chwili kompilacji programu. Oznacza to, że użytkownik nie może określać rozmiaru tablicy w trakcie działania aplikacji (wspomniane ograniczenie dotyczy tylko i wyłącznie tablicy tworzonej w powyższy sposób). Poniższy kod prezentuje nieprawidłowe tworzenie tablicy, którego nie można stosować w kodzie.**
```C++
//UWAGA! Ten przykład pokazuje jak NIE NALEŻY tworzyć tablicy.
int iloscElementow;
std::cin >> iloscElementow;
int tablica[ iloscElementow ]; //TEN ZAPIS JEST NIEPRAWIDŁOWY! Nie można używać zmiennej do tworzenia tablicy. Można użyć natomiast stałej.
```

**Uwaga!
Wychodząc poza zakres tablicy narażasz się na błąd krytyczny aplikacji. Pamiętaj więc, aby zwracać szczególną uwagę na indeksy jakie ustawiasz odwołując się do elementu tablicy.**

```c++
    int tab[4]={2,32,43,56};
    cout<<tab[0]<<endl; // 2
    cout<<tab<<endl;  // 0x7ffdaa0716f0 (ADRES! pierwszego elementu)
    cout<<tab+1<<endl; // 0x7ffdaa0716f4 (adres drugiego)
    cout<<*tab<<endl;  // 2 (pierwszy element)
    cout<<*tab+1<<endl; // 3 (pierwszy element +1)
    cout<<*(tab+1)<<endl; // 32 (drugi element)
```

### [19. Przekazywanie tablic jednowymiarowych do funkcji](https://cpp0x.pl/kursy/324) 
> Niniejszy rozdział pokazuje podstawowe techniki przekazywania tablic jednowymiarowych do funkcji.

```C++
void sposob_1( int tablica[ 123 ] ); // gdzie 123 to liczba elementów w tablicy
void sposob_2( int tablica[] );
void sposob_3( int * tablica );
```
**Kompilator wszystkie omówione zapisy zinterpretuje jako wskaźnik. Wskaźnik w rzeczywistości jest liczbą, która wskazuje na pierwszą komórkę pamięci zawierającą dane.**

 **Tablice przekazywane do funkcji nigdy nie są kopiowane. Oznacza to, że w funkcji masz bezpośredni dostęp do danych, które znajdują się w tablicy. Modyfikacja danych jest globalna, bowiem pracujesz na oryginalnych danych tablicy, która została przekazana do funkcji!!!**

### [20. Funkcje, a słowo kluczowe return](https://cpp0x.pl/kursy/339) 
> Jak działa słowo kluczowe return w funkcjach i jakie są praktyczne zalety z właściwego używania wspomnianego słowa kluczowego.

**Słowo kluczowe return w funkcjach niezwracających wartości**
_ Słowo kluczowe return może występować w takich funkcjach. Pełni ono taką samą rolę jak w funkcjach, które zwracają wartość z tą różnicą, że wartości żadnej nie zwraca. Skoro funkcja nie zwraca żadnej wartości to i za słowem kluczowym return również nie umieszczamy żadnej wartości._
```c++
void wyswietl( int tablica[], int ile )
{
    if( ile <= 0 )
    {
        std::cout << "Tablica jest pusta." << std::endl;
        return;
    } //if
   
    int i = 0;
    do
    {
        std::cout << tablica[ i ] << ", ";
        i++;
    } while( i < ile );
   
    std::cout << std::endl;
}
```
**Pamiętaj, że funkcja, która zwraca wartość musi zwracać ją zawsze.**

Jeżeli mamy słowo `return` w funkcji ale nie dla wszystkich warunków pojawi się ostrzeżenie nie błąd.  Ostrzeżenie to informuje, że funkcja nie uwzględnia wszystkich możliwych ścieżek przejścia, co w konsekwencji może dla pewnych danych spowodować niezdefiniowane zachowanie kodu. 

### [21. Losowanie bez powtórzeń](https://cpp0x.pl/kursy/293) 
> Losowanie liczb całkowitych bez powtórzeń.

    1. Losuję liczbę z przedziału który mnie interesuje;
    2. Sprawdzam, czy wylosowana liczba przypadkiem wcześniej już nie padła;
    3. Jeżeli wylosowana liczba nie padła zapisuję ją do puli liczb wylosowanych i zwiększam liczbę wylosowanych liczb.
    4. Jeżeli wylosowana liczba padła wracam do kroku 1.
    5. Sprawdzam, czy wylosowałem już tyle liczb ile potrzebuję. Jeżeli nie - przechodzę do punktu 1.

### [22. Pętla for](https://cpp0x.pl/kursy/294) 
> Omówienie pętli for

```
int i;
for( i = 1; i <= 10; i++ )
{
    //Powtarzany blok instrukcji
}
```
```
int i;
for( i = 1; i <= 10; i++ )
     jedna_powtarzana_instrukcja;
```
```
for( int i = 1; i <= 10; i++ ) //i+=2
{
    //Powtarzany blok instrukcji
}
```
```c++11
// initialize an int array
int num[3] = {1, 2, 3};

// use of ranged for loop
for (int var : num) {
    // code
}
```
```
// access memory location of elements of num
for (int &var : num) {
    // code
}
```
```
// collection is not modified in the loop
for (const int &var : num) {
    // code
}
```

