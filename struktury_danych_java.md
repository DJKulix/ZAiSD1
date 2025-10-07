# Implementacje struktur danych w Javie

Poniżej znajdują się kompletne implementacje czterech podstawowych struktur danych w języku Java: tablicy dynamicznej, listy jednokierunkowej, listy dwukierunkowej oraz drzewa BST.

---

## 1. Tablica dynamiczna (`IntDynArray`)

```java
public class IntDynArray {
    private int[] table;
    private int nElems;

    public IntDynArray(int maxSize) {
        table = new int[maxSize];
        nElems = 0;
    }

    public void add(int value) {
        if (nElems >= table.length) {
            int[] locTable = new int[table.length * 2];
            for (int i = 0; i < table.length; i++) locTable[i] = table[i];
            table = locTable;
        }
        table[nElems] = value;
        nElems++;
    }

    public int get(int index) { return table[index]; }

    public int size() { return nElems; }

    public boolean remove(int index) {
        if (nElems == 0) return false;
        for (int j = index; j < nElems - 1; j++) {
            table[j] = table[j + 1];
        }
        nElems--;
        return true;
    }

    public int find(int searchElem) {
        for (int j = 0; j < nElems; j++) {
            if (table[j] == searchElem) return j;
        }
        return -1;
    }

    public void print() {
        for (int i = 0; i < nElems; i++) System.out.print(get(i) + " ");
        System.out.println();
    }

    public static void main(String[] args) {
        IntDynArray dynArray = new IntDynArray(5);
        dynArray.add(11);
        dynArray.add(33);
        dynArray.add(22);
        dynArray.add(44);
        dynArray.print();

        dynArray.remove(1);
        dynArray.remove(2);
        dynArray.print();

        dynArray.add(55);
        dynArray.add(66);
        dynArray.print();
    }
}
```

---

## 2. Lista jednokierunkowa (`LinkedList`)

```java
public class ListElem {
    public int iData;
    public ListElem next;

    public ListElem(int iData) {
        this.iData = iData;
        next = null;
    }

    public void printElem() { System.out.print(iData); }
}

public class LinkedList {
    private ListElem first;

    public LinkedList() { first = null; }

    public boolean isEmpty() { return (first == null); }

    public void insertFirst(int value) {
        ListElem newElem = new ListElem(value);
        newElem.next = first;
        first = newElem;
    }

    public ListElem deleteFirst() {
        if (isEmpty()) return null;
        ListElem temp = first;
        first = first.next;
        return temp;
    }

    public ListElem find(int elem) {
        if (isEmpty()) return null;
        ListElem current = first;
        while (current.iData != elem) {
            if (current.next == null) return null;
            else current = current.next;
        }
        return current;
    }

    public ListElem delete(int elem) {
        if (isEmpty()) return null;
        ListElem current = first;
        ListElem previous = null;
        while (current.iData != elem) {
            if (current.next == null) return null;
            else {
                previous = current;
                current = current.next;
            }
        }
        if (previous == null) first = first.next;
        else previous.next = current.next;
        return current;
    }

    public void printList() {
        System.out.print("Lista (początek-->koniec): ");
        ListElem current = first;
        while (current != null) {
            System.out.print(current.iData + " ");
            current = current.next;
        }
        System.out.println();
    }

    public static void main(String[] args) {
        LinkedList theList = new LinkedList();
        theList.insertFirst(22);
        theList.insertFirst(44);
        theList.insertFirst(66);
        theList.insertFirst(88);
        theList.printList();

        ListElem fElem = theList.find(44);
        if (fElem != null) System.out.println("Znaleziono " + fElem.iData);
        else System.out.println("Nie znaleziono 44");

        ListElem dElem = theList.delete(66);
        if (dElem != null) System.out.println("Usunięto " + dElem.iData);
        else System.out.println("Nie można usunąć elementu");

        theList.printList();
    }
}
```

---

## 3. Lista dwukierunkowa (`DoublyLinkedList`)

```java
public class DListElem {
    public int iData;
    public DListElem next;
    public DListElem previous;

    public DListElem(int iData) {
        this.iData = iData;
        next = null;
        previous = null;
    }

    public void printElem() { System.out.print(iData); }
}

public class DoublyLinkedList {
    private DListElem first;
    private DListElem last;

    public DoublyLinkedList() {
        first = null;
        last = null;
    }

    public boolean isEmpty() { return first == null; }

    public void insertFirst(int value) {
        DListElem newElem = new DListElem(value);
        if (isEmpty()) last = newElem;
        else first.previous = newElem;
        newElem.next = first;
        first = newElem;
    }

    public void insertLast(int value) {
        DListElem newElem = new DListElem(value);
        if (isEmpty()) first = newElem;
        else {
            last.next = newElem;
            newElem.previous = last;
        }
        last = newElem;
    }

    public DListElem deleteFirst() {
        if (isEmpty()) return null;
        DListElem temp = first;
        if (first.next == null) last = null;
        else first.next.previous = null;
        first = first.next;
        return temp;
    }

    public DListElem deleteLast() {
        if (isEmpty()) return null;
        DListElem temp = last;
        if (first.next == null) first = null;
        else last.previous.next = null;
        last = last.previous;
        return temp;
    }

    public void printForward() {
        System.out.print("Forward: ");
        DListElem current = first;
        while (current != null) {
            System.out.print(current.iData + " ");
            current = current.next;
        }
        System.out.println();
    }

    public static void main(String[] args) {
        java.util.LinkedList<String> list = new java.util.LinkedList<>();
        list.addLast("Ala");
        list.addLast("Ola");
        list.addLast("Tola");
        System.out.println(list);
    }
}
```

---

## 4. Drzewo BST (`BSTree`)

```java
public class TreeNode {
    public int iData;
    public TreeNode parent;
    public TreeNode left;
    public TreeNode right;

    public TreeNode() {
        iData = 0;
        parent = null;
        left = null;
        right = null;
    }

    public TreeNode(int val) {
        this();
        iData = val;
    }
}

public class BSTree {
    private TreeNode root;

    public BSTree() {
        root = null;
    }

    public void insert(int elem) {
        TreeNode newNode = new TreeNode(elem);
        if (root == null) {
            root = newNode;
            return;
        } else {
            TreeNode current = root;
            while (true) {
                TreeNode parent = current;
                if (elem < current.iData) {
                    current = current.left;
                    if (current == null) {
                        parent.left = newNode;
                        newNode.parent = parent;
                        return;
                    }
                } else {
                    current = current.right;
                    if (current == null) {
                        parent.right = newNode;
                        newNode.parent = parent;
                        return;
                    }
                }
            }
        }
    }

    public boolean find(int elem) {
        if (root == null) return false;
        TreeNode current = root;
        while (current != null) {
            if (current.iData == elem) return true;
            if (elem < current.iData) current = current.left;
            else current = current.right;
        }
        return false;
    }

    public void delete(int elem) {
        TreeNode node = getNode(elem);
        if (node == null) return;
        if (node.left == null && node.right == null) deleteWithoutChilds(node);
        else if (node.left != null && node.right == null) deleteWithOneLeftChild(node);
        else if (node.left == null && node.right != null) deleteWithOneRightChild(node);
        else deleteWithTwoChilds(node);
    }

    private TreeNode getNode(int elem) {
        TreeNode current = root;
        while (current != null) {
            if (current.iData == elem) return current;
            if (elem < current.iData) current = current.left;
            else current = current.right;
        }
        return null;
    }

    private void deleteWithoutChilds(TreeNode current) {
        if (current == root) root = null;
        else {
            if (current.parent.left == current) current.parent.left = null;
            else current.parent.right = null;
        }
    }

    private void deleteWithOneLeftChild(TreeNode current) {
        if (current == root) root = current.left;
        else if (current.parent.left == current) current.parent.left = current.left;
        else current.parent.right = current.left;
        if (current.left != null) current.left.parent = current.parent;
    }

    private void deleteWithOneRightChild(TreeNode current) {
        if (current == root) root = current.right;
        else if (current.parent.left == current) current.parent.left = current.right;
        else current.parent.right = current.right;
        if (current.right != null) current.right.parent = current.parent;
    }

    private void deleteWithTwoChilds(TreeNode current) {
        TreeNode successor = getSuccessor(current);
        if (successor.left == null && successor.right == null) deleteWithoutChilds(successor);
        else deleteWithOneRightChild(successor);

        TreeNode parentCurr = current.parent;
        if (parentCurr == null) {
            root = successor;
            successor.parent = null;
        } else {
            if (parentCurr.left == current) parentCurr.left = successor;
            else parentCurr.right = successor;
            successor.parent = parentCurr;
        }

        successor.left = current.left;
        if (successor.left != null) successor.left.parent = successor;
        successor.right = current.right;
        if (successor.right != null) successor.right.parent = successor;
    }

    private TreeNode getSuccessor(TreeNode node) {
        TreeNode current = node.right;
        while (current.left != null) current = current.left;
        return current;
    }

    public void inorder() { inorder(root); System.out.println(); }
    private void inorder(TreeNode node) {
        if (node != null) {
            inorder(node.left);
            System.out.print(node.iData + " ");
            inorder(node.right);
        }
    }

    public static void main(String[] args) {
        BSTree tree = new BSTree();
        int[] vals = {50,25,75,12,37,43,30,33,87,63,97};
        for (int v : vals) tree.insert(v);
        tree.inorder();
    }
}
```
## 📊 Porównanie struktur danych

| Struktura danych        | Sposób przechowywania danych            | Dostęp do elementu | Wstawianie | Usuwanie | Dodatkowe informacje |
|--------------------------|----------------------------------------|--------------------|-------------|-----------|----------------------|
| **Tablica statyczna**   | Ciągła pamięć (stały rozmiar)          | O(1) – indeks      | – (brak)    | – (brak)  | Rozmiar określony przy tworzeniu |
| **Tablica dynamiczna**  | Ciągła pamięć (automatyczne zwiększanie) | O(1) – indeks      | O(1)\* / O(n) | O(n)    | Kopiowanie przy rozszerzeniu |
| **Lista jednokierunkowa** | Elementy połączone wskaźnikami (next)  | O(n) – liniowy     | O(1) – początek | O(1)–O(n) | Brak indeksowania |
| **Lista dwukierunkowa** | Wskaźniki next/prev                    | O(n) – liniowy     | O(1) – początek/koniec | O(1)–O(n) | Dostęp w obu kierunkach |
| **Stos**                | Oparta na tablicy lub liście           | O(1) – top         | O(1) – push | O(1) – pop | Zasada LIFO |
| **Kolejka**             | Oparta na liście lub tablicy cyklicznej | O(1) – front/back  | O(1) – enqueue | O(1) – dequeue | Zasada FIFO |
| **Drzewo BST**          | Węzły połączone wskaźnikami            | O(log n) średnio   | O(log n)   | O(log n)  | Zależy od zrównoważenia drzewa |
| **Tablica mieszająca (Hash Table)** | Rozproszona tablica z funkcją hash | O(1) średnio | O(1) | O(1) | Możliwe kolizje (łańcuchy) |

\* – średnio O(1) dla dodawania na końcu, ale O(n) w momencie relokacji tablicy.
