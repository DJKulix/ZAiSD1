# 🧩 Abstrakcyjne struktury danych

## Czym są struktury danych?
- **Struktura danych** to sposób uporządkowania informacji (danych).  
- **Abstrakcyjne struktury danych** – koncepcyjne modele logiczne (np. stos, kolejka, lista, słownik, drzewo, graf).  
- **Konkretne struktury danych** – fizyczne realizacje w pamięci (np. tablica dynamiczna, lista powiązana, drzewo binarne, tablica haszująca).  
- Konkretne struktury **implementują** abstrakcyjne struktury danych.

---

## 📜 Lista
Lista to uporządkowany ciąg elementów:  
`L = [x₁, x₂, …, xₙ]`  
- Skrajne elementy: **x₁** (lewy koniec), **xₙ** (prawy koniec).  
- Długość listy: `|L| = n`.  
- Pusta lista: `L = []`.

### Operacje:
- `AddFirst(L, x)` – wstawienie na początek  
- `AddLast(L, x)` – wstawienie na koniec  
- `Add(L, x, i)` – wstawienie na pozycję *i*  
- `RemoveFirst(L)` / `RemoveLast(L)` / `Remove(L, i)` / `Remove(L, x)` – usuwanie  
- `Find(L, x)` – wyszukiwanie elementu  
- `Get(L, i)` – pobranie elementu  
- `IsEmpty(L)` / `Size(L)` – sprawdzenie stanu listy  

---

## 🧱 Typy list

| Typ listy | Dostęp | Przeglądanie | Typowe przykłady |
|------------|--------|---------------|------------------|
| **Jednostronna (jednokierunkowa)** | od lewej do prawej | liniowe (GetNext) | lista jednokierunkowa |
| **Dwustronna (jednokierunkowa z dwoma końcami)** | początek + koniec | liniowe | lista dwustronna |
| **Dwukierunkowa** | pełny dostęp | w obie strony (GetNext, GetPrevious) | lista dwukierunkowa |
| **Z bezpośrednim dostępem** | poprzez numer | natychmiastowy | lista tablicowa |

---

## 🧩 Stos (Stack)
Lista, w której elementy dodaje się i usuwa **tylko z jednego końca** (LIFO – *Last In, First Out*).

**Operacje:**
- `Push(x)` – dodanie (AddLast)
- `Pop()` – usunięcie ostatniego (RemoveLast)
- `Peek()` – podejrzenie szczytu
- `IsEmpty()` – czy pusty?

**Zastosowania:**  
- zarządzanie wywołaniami funkcji  
- cofanie operacji (Undo)  
- obliczenia ONP  

---

## 🚏 Kolejka (Queue)
Lista, w której elementy dodaje się z jednej strony, a usuwa z drugiej (FIFO – *First In, First Out*).

**Operacje:**
- `Insert(x)` – dodanie na koniec (AddLast)
- `Remove()` – usunięcie z początku (RemoveFirst)
- `Peek()` – podgląd początku
- `IsEmpty()` – czy pusta?

---

## 🎯 Kolejka priorytetowa
Modyfikacja kolejki, w której każdy element ma przypisany **priorytet**.  
- Pobierany jest element o najwyższym priorytecie.  
- Można ją zaimplementować np. przez listę uporządkowaną lub kopiec.

---

## 🔗 Listy uporządkowane
- **Lista uporządkowana** – elementy w kolejności względem relacji porządku.  
  Wstawianie wymaga przeglądania (AddOrdered).  
- **Lista z bezpośrednim dostępem** – dostęp przez numer indeksu.  
  Możliwość wyszukiwania binarnego.

---

## ∈ Zbiór (Set)
Zbiór to kolekcja unikalnych elementów, bez określonego porządku.  
`S = {x₁, x₂, …, xₙ}`

**Operacje:**
- `Insert(x, S)` – dodanie elementu  
- `Delete(x, S)` – usunięcie  
- `Member(x, S)` – sprawdzenie przynależności  
- `Union(A, B)` – suma  
- `Intersection(A, B)` – część wspólna  
- `Difference(A, B)` – różnica  

**Implementacje:** tablicowa, dowiązaniowa, tablica haszująca.

---

## 📖 Słownik (Dictionary / Map)
Kolekcja **par (klucz, wartość)**.  
Umożliwia dostęp do wartości przez klucz.

**Operacje:**
- `Put(M, k, v)` – dodanie pary  
- `Get(M, k)` – pobranie wartości  
- `ContainsKey(M, k)` / `ContainsValue(M, v)` – sprawdzenie istnienia  
- `Remove(M, k)` – usunięcie par z danym kluczem  

**Implementacje:** tablica dynamiczna, lista powiązana, drzewo binarne, tablica haszująca.

---

## 🌳 Drzewo (Tree)
Drzewo to **graf acykliczny i spójny**, w którym jeden wierzchołek jest korzeniem.  
Każdy węzeł (poza korzeniem) ma dokładnie jednego rodzica.

**Pojęcia:**
- **Korzeń** – wierzchołek główny  
- **Liść** – węzeł bez dzieci  
- **Poziom** – długość ścieżki od korzenia  
- **Wysokość drzewa** – liczba poziomów

**Operacje:**
- `GetRoot(T)` – zwróć korzeń  
- `InsertNode(T, u, v)` – dodaj węzeł v jako dziecko u  
- `DeleteNode(T, v)` – usuń węzeł v  
- `ParentNode(T, v)` – rodzic v  
- `LeftChildNode(T, v)` / `NextChildNode(T, v, u)` – dostęp do dzieci  

**Implementacje:** dowiązaniowa (węzły mają referencje do dzieci), tablicowa (macierz lub lista sąsiedztwa).

---

## 🔷 Graf (Graph)
Graf `G = (V, E)` składa się ze zbioru wierzchołków `V` i zbioru krawędzi `E`.

**Rodzaje:**
- **Skierowany (digraf)** – krawędzie uporządkowane `(v₁, v₂)`
- **Nieskierowany** – krawędzie nieuporządkowane `{v₁, v₂}`

**Pojęcia:**
- **Ścieżka (path)** – ciąg wierzchołków połączonych krawędziami  
- **Cykl** – ścieżka, w której pierwszy i ostatni wierzchołek są tym samym  
- **Graf acykliczny** – bez cykli  
- **Spójność** – każdy wierzchołek można osiągnąć z innego  

**Operacje:**
- `AddVertex(G, v)` / `AddEdge(G, v1, v2)`  
- `RemoveVertex(G, v)` / `RemoveEdge(G, v1, v2)`  
- `FirstVertexIndex(G, v)` / `NextVertexIndex(G, v, i)`  

**Reprezentacje:**
- **Lista sąsiedztwa** – lista wierzchołków sąsiadujących z każdym wierzchołkiem  
- **Macierz sąsiedztwa** – macierz `A[n][n]`, gdzie `A[i][j]=1`, jeśli istnieje krawędź *(i,j)*  
