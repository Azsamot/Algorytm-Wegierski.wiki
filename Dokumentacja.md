# Algorytm Węgierski
## Zadanie
### Treść
24. Optymalne przypisanie *n* pracowników do *n* maszyn (algorytm węgierski).
### Opis problemu
Mamy do dyspozycji *n* pracowników i tyle samo maszyn. Efektywność każdego pracownika dla pracy przy danej maszynie jest znana. Poszczególne wartości można w łatwy sposób przedstawić za pomocą macierzy. Naszym zadaniem jest przypisanie pracowników do maszyn tak, aby w sumie ich praca była wykonywana w najbardziej efektywny sposób.  
## Opis algorytmu
* **Krok 1:** Dla każdego wiersza szukamy jego minimum i odejmujemy je od każdego elementu w tym wierszu.
* **Krok 2:** Dla każdej kolumny szukamy jej minimum i odejmujemy je od każdego elementu w tej kolumnie.

* **Krok 3:** Wszystkie zera zakreślamy jak najmniejszą liczbą linii.
  * Jeśli liczba linii jest równa rozmiarowi macierzy to przechodzimy do **kroku 4**.
  * W przeciwnym przypadku: znajdujemy minimum wśród niezakreślonych elementów, odejmujemy je od wszystkich 
    niezakreślonych elementów i dodajemy do wszystkich elementów leżących na przecięciu dwóch linii i powtarzamy **krok 3**.
* **Krok 4:** Zaczynając od pierwszego wiersza, wybieramy jedno zero dla każdego wiersza, przy czym wykreślamy inne zera w kolumnie i wierszu, w którym występuje zakreślone zero.
## Złożoność obliczeniowa
 **Krok 1:** O(n<sup>2</sup>)  
 **Krok 2:** O(n<sup>2</sup>)  
 **Krok 3:** O(n<sup>3</sup>)  
 **Krok 4:** O(n<sup>3</sup>)  
 **Końcowe przypisanie:** O(n<sup>2</sup>)  
 <br>**Całość:** O(n<sup>3</sup>)
## Instrukcja obsługi
 Po uruchomieniu programu wyświetla się powitanie oraz proste menu.
* Użytkownik ma do wyboru jedną z trzech opcji:
1. ***Wpisz macierz*** - pozwala na własnoręczne wpisanie naturalnych wartości w macierz  
(**Uwaga!** Liczby powyżej 9999 mogą powodować nieprawidłowe wyświetlanie macierzy)
2. ***Wygeneruj macierz losowo*** - generuje macierz z losowymi wartościami w zakresie <1, 9999>
3. ***O programie*** - wyświetla krótką informację o programie oraz jego autorów
4. ***Wyjdź*** - zamyka program
* Należy wpisać numer wybranej opcji i nacisnąć klawisz *enter*.
* Po wybraniu opcji **1** lub **2** należy ponownie wybrać jedną z trzech opcji:
1. ***Wyświetl tylko wynik*** - wyświetla wyłącznie macierz oraz wynik będący sumą wybranych efektywności
2. ***Wyświetl krok po kroku*** - wyświetla macierz wejściową oraz jej przekształcenia wykonywane w kolejnych krokach
3. ***Wyjdź*** - zamyka program
* Ponownie należy wpisać numer wybranej opcji i nacisnąć klawisz *enter*.
* Program poprosi o podanie rozmiaru macierzy, czyli liczbę *n* - należy ją wpisać i nacisnąć klawisz *enter*.
* Jeśli wybrana została opcja **wpisz macierz**, to należy po kolei podać wartości poszczególnych elementów macierzy i zatwierdzić ją klawiszem *enter*.  
Program wyświetla informację o aktualnie uzupełnianym elemencie w formacie **[**_w_**,** _k_**]**, gdzie *w* oznacza 
numer wiersza, a *k* numer kolumny oraz *w*, *k* &#8712; <0, *n* - 1>.
* Wyświetlanie wyniku w przypadku wybrania opcji nr **2**:
  * Na początku zostaje wyświetlona macierz wejściowa.  
   ![](https://github.com/Azsamot/Algorytm-Wegierski/blob/master/wejściowa.png)  
  * W każdym kroku wyświetlają się następujące macierze (z wyjątkiem kroku 1 i 2, tam wyświetlają się tylko 2 pierwsze z poniższych macierzy):  
    * Macierz z zaznaczonymi zerami (w kroku 3 po odjęciu minimum w wierszach i kolumnach, w każdym kolejnym po kroku 4 (**Uwaga!** chodzi o krok 4 algorytmu, nie krok 4 obliczeń))  
   ![](https://github.com/Azsamot/Algorytm-Wegierski/blob/master/zeraniezalezne.png)   
    * Macierz pomocnicza z zaznaczonymi zerami niezależnymi - 1 oznacza zero niezależne, 2 oznacza zero, które zostało skreślone przez wybór zera niezależnego w tym samym wierszu/kolumnie, 0 oznacza inną wartość niebędącą zerem.  
   ![](https://github.com/Azsamot/Algorytm-Wegierski/blob/master/zeraniezaleznepom.png) 
    * Macierz jak najmniejszej liczby linii potrzebnych do zakrycia zer - 1 oznacza wartość zakreśloną przez linię, 2 oznacza wartość na przecięciu obu linii, 0 oznacza wartość niezakreśloną przez żadną linię.   
   ![](https://github.com/Azsamot/Algorytm-Wegierski/blob/master/linie.png)  
  * Aby przejść do kolejnego kroku należy wcisnąć dowolny przycisk.
* W obu przypadkach, na koniec zostaje wyświetlona macierz wejściowa wraz z zaznaczonymi na zielono wybranymi przez algorytm wartościami w poszczególnych wierszach oraz suma tych wartości.  
   ![](https://github.com/Azsamot/Algorytm-Wegierski/blob/master/wartości.png)  
* Program kończy działanie i ponownie wyświetla początkowe menu.
## Przykład
|          |  Maszyna1     | Maszyna2      | Maszyna3      |
| -------- |:-------------:|:-------------:|:-------------:|
|Pracownik1|       2       |       3       |        3      |
|Pracownik2|       3       |       2       |        3      |
|Pracownik3|       3       |       3       |        2      |

|          |  Maszyna1     | Maszyna2      | Maszyna3      |
| -------- |:-------------:|:-------------:|:-------------:|
|Pracownik1|       0       |       1       |        1      |
|Pracownik2|       1       |       0       |        1      |
|Pracownik3|       1       |       1       |        0      |

Już po jednym kroku (odjęcie minimum wiersza w każdym wierszu) widać, że możemy przypisać Pracownika1 do Maszyny1, Pracownika2 do Maszyny2 i Pracownika3 do Maszyny3.
