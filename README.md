# Data structures and algorithms in C++

A collection of 57 C++ exercises across ten assignments. Each source file is a separate exercise. Start with a topic below or compile one example directly.

## Try two examples

From the repository root, use a C++17 compiler. Several exercises use GNU headers, so the examples use `g++`.

```bash
g++ -std=c++17 assignment_9/hostel/1.cpp -o bfs
./bfs
```

The breadth-first traversal starts at vertex 0 and prints `0 1 2 3 4` for the graph embedded in the source. With adjacency lists, it takes O(V + E) time and O(V) auxiliary space.

```bash
g++ -std=c++17 assignment_10/hostel/1.cpp -o duplicates
printf '5\n4 7 2 4 9\n' | ./duplicates
```

This program reads the count followed by the integers. It prints `true` because 4 repeats. The hash set uses O(n) space and gives expected O(n) time.

## Topic index

| Assignment | Topics to explore |
| --- | --- |
| [01](assignment_one/) | Array operations, duplicate removal and matrix sums |
| [02](assignment_two/) | [Binary search](assignment_two/1.cpp), [bubble sort](assignment_two/2.cpp) and related exercises |
| [03](assignement_three/) | Stacks and infix-to-postfix conversion |
| [04](assignment_four/) | Queues, interleaving and first non-repeating characters |
| [05](assignment_5/) | Linked list insertion and deletion |
| [06](assignment_six/) | Linked list manipulation and traversal |
| [07](assignment_7/) | Sorting algorithms, including selection sort and quicksort |
| [08](assignment_8/) | Binary trees and depth calculations |
| [09](assignment_9/) | Graph traversal and disjoint sets |
| [10](assignment_10/) | Hash sets and duplicate detection |

Some assignments separate `lab` and `hostel` exercises. Check `main()` in the selected file to see whether it uses an embedded example or reads standard input.
