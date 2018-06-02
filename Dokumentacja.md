# Algorytm Węgierski
## Zadanie
### Treść
24. Optymalne przypisanie *n* pracowników do *n* maszyn (algorytm węgierski).
### Opis problemu
Mamy do dyspozycji *n* pracowników i tyle samo maszyn. Efektywność każdego pracownika dla pracy przy danej maszynie jest znana. Poszczególne wartości można w łatwy sposób przedstawić za pomocą macierzy. Naszym zadaniem jest przypisanie pracowników do maszyn tak, aby w sumie ich praca była wykonywana w najbardziej efektywny sposób.
## Instrukcja obsługi
 Po uruchomieniu programu wyświetla się powitanie oraz proste menu.
* Użytkownik ma do wyboru jedną z trzech opcji:
1. ***Wpisz macierz*** - pozwala na własnoręczne wpisanie naturalnych wartości w macierz (**Uwaga!** Liczby powyżej 9999 mogą powodować nieprawidłowe wyświetlanie macierzy)
2. ***Wygeneruj macierz losowo*** - generuje macierz z losowymi wartościami w zakresie <1, 9999>
3. ***O programie*** - wyświetla krótką informację o programie oraz jego autorów
4. ***Wyjdź*** - zamyka program
* Należy wpisać numer wybranej opcji i nacisnąć klawisz *enter*.
* Po wybraniu opcji **1** lub **2** należy ponownie wybrać jedną z trzech opcji:
1. ***Wyświetl tylko wynik*** - wyświetla wyłącznie macierz oraz wynik będący sumą wybranych efektywności
2. ***Wyświetl krok po kroku*** - wyświetla macierz wejściową oraz jej przekształcenia wykonywane w kolejnych krokach
3. ***Wyjdź*** - zamyka program
* Wyświetlanie wyniku w przypadku wybrania opcji nr 2:
  * Na początku zostaje wyświetlona macierz wejściowa oraz pierwszy krok przekształceń.
  * <!---opis---> 
  * Aby przejść do kolejnego kroku należy wcisnąć dowolny przycisk.
* W obu przypadkach, na koniec zostaje wyświetlona macierz wejściowa wraz z zaznaczonymi na zielono wybranymi przez algorytm wartościami w poszczególnych wierszach oraz suma tych wartości.
* Program kończy działanie i ponownie wyświetla początkowe menu.

## Opis algorytmu
* **Krok 1:** Dla każdego wiersza szukamy jego minimum i odejmujemy od niego to minimum.
* **Krok 2:** Dla każdej kolumny szukamy jej minimum i odejmujemy od niej to minimum.
* **Krok 3:** Wszystkie zera zakreślamy jak najmniejszą liczbą linii.
  * Jeśli liczba linii jest równa rozmiarowi macierzy to przechodzimy do **kroku 4**.
  * W przeciwnym przypadku: znajdujemy minimum wśród niezakreślonych elementów, odejmujemy je od wszystkich 
    niezakreślonych elementów i dodajemy do wszystkich elementów leżących na przecięciu 2 linii i powtarzamy **krok 3**.
* **Krok 4:** Zaczynając od pierwszego wiersza wybieramy jedno zero dla każdego wiersza przy czym wykreślamy inne zera w kolumnie i wierszu, w którym występuje zakreślone zero.
## Przykłady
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

Po jednym kroku (odjęcie minimum wiersza w każdym wierszu) widać, że możemy przypisać Pracownika1 do Maszyny1, Pracownika2 do Maszyny2 i Pracownika3 do Maszyny3.

## Złożoność obliczeniowa
