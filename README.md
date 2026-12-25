# LeetCode Solutions (C++)

![Language](https://img.shields.io/badge/Language-C%2B%2B17-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Study Plan](https://img.shields.io/badge/Study%20Plan-LeetCode%2075-FFA116?style=flat-square&logo=leetcode&logoColor=white)
![Progress](https://img.shields.io/badge/Solved-5%20%2F%2075-2EA44F?style=flat-square)

Коллекция моих решений алгоритмических задач с платформы [LeetCode](https://leetcode.com/) на **C++** в рамках трека **LeetCode 75**.  
Каждое решение оформлено как отдельный самодостаточный `.cpp`-файл с `main()` для локальной сборки и проверки, а в таблице зафиксированы использованный подход и оценка асимптотической сложности по времени и памяти.

---

## 📊 Прогресс

| Сложность | Решено |
| :--- | :---: |
| 🟢 Easy | 5 |
| 🟡 Medium | 0 |
| 🔴 Hard | 0 |
| **Всего (LeetCode 75)** | **5 / 75 (6.7%)** |

<details>
<summary>📋 Дорожная карта по темам (LeetCode 75)</summary>

| Раздел | Прогресс |
| :--- | :---: |
| Array / String | 5 / 9 |
| Two Pointers | 0 / 4 |
| Sliding Window | 0 / 4 |
| Prefix Sum | 0 / 2 |
| Hash Map / Set | 0 / 4 |
| Stack | 0 / 3 |
| Queue | 0 / 2 |
| Linked List | 0 / 4 |
| Binary Tree — DFS | 0 / 6 |
| Binary Tree — BFS | 0 / 2 |
| Binary Search Tree | 0 / 2 |
| Graphs — DFS | 0 / 4 |
| Graphs — BFS | 0 / 2 |
| Heap / Priority Queue | 0 / 4 |
| Binary Search | 0 / 4 |
| Backtracking | 0 / 2 |
| DP — 1D | 0 / 4 |
| DP — Multidimensional | 0 / 4 |
| Bit Manipulation | 0 / 3 |
| Trie | 0 / 2 |
| Intervals | 0 / 2 |
| Monotonic Stack | 0 / 2 |

</details>

---

## 🧩 Решённые задачи

### 1. Array / String (`5 / 9`)

| № | Задача | Сложность | Решение | Подход | Time / Space |
| :--- | :--- | :---: | :---: | :--- | :---: |
| 1768 | [Merge Strings Alternately](https://leetcode.com/problems/merge-strings-alternately/) | 🟢 Easy | [mergeAlternately.cpp](./01_Array_String/mergeAlternately.cpp) | Поочерёдное слияние символов двух строк за один проход | `O(n + m)` / `O(n + m)` |
| 1071 | [Greatest Common Divisor of Strings](https://leetcode.com/problems/greatest-common-divisor-of-strings/) | 🟢 Easy | [gcdOfStrings.cpp](./02_gcd_Of_Strings/gcdOfStrings.cpp) | Проверка `s1 + s2 == s2 + s1`, алгоритм Евклида (`GCD`) для длин и выделение префикса | `O(n + m)` / `O(n + m)` |
| 1431 | [Kids With the Greatest Number of Candies](https://leetcode.com/problems/kids-with-the-greatest-number-of-candies/) | 🟢 Easy | [kidsWithCandies.cpp](./03_Kids_Candies/kidsWithCandies.cpp) | Поиск максимума (`std::max_element`) и линейная проверка каждого элемента | `O(n)` / `O(n)` |
| 605 | [Can Place Flowers](https://leetcode.com/problems/can-place-flowers/) | 🟢 Easy | [canPlaceFlowers.cpp](./04_Can_Place_Flowers/canPlaceFlowers.cpp) | Жадный алгоритм (Greedy): подсчёт серий нулей между единицами с учётом границ | `O(n)` / `O(1)` |
| 345 | [Reverse Vowels of a String](https://leetcode.com/problems/reverse-vowels-of-a-string/) | 🟢 Easy | [reverseVowels.cpp](./05_Reverse_Vowels/reverseVowels.cpp) | Два указателя (Two Pointers) с двух концов, обмен гласных in-place | `O(n)` / `O(1)` |
| 151 | [Reverse Words in a String](https://leetcode.com/problems/reverse-words-in-a-string/) | 🟡 Medium | ⏳ В процессе | — | — |

<sub>* В оценке памяти учитывается буфер результата, если задача требует вернуть новую строку или вектор; для in-place и булевых решений указана дополнительная память.</sub>

---

## 📁 Структура репозитория

```text
leetcode-cpp/
├── 01_Array_String/
│   └── mergeAlternately.cpp
├── 02_gcd_Of_Strings/
│   └── gcdOfStrings.cpp
├── 03_Kids_Candies/
│   └── kidsWithCandies.cpp
├── 04_Can_Place_Flowers/
│   └── canPlaceFlowers.cpp
├── 05_Reverse_Vowels/
│   └── reverseVowels.cpp
└── README.md
```

---

## ⚙️ Локальный запуск

Для компиляции и запуска любого решения достаточно компилятора с поддержкой **C++17** (`g++` или `clang++`):

```bash
g++ -std=c++17 -O2 -Wall -Wextra 05_Reverse_Vowels/reverseVowels.cpp -o reverseVowels
./reverseVowels
```
