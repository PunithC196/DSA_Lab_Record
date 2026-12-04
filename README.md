# Data Structures and Algorithms (DSA) Lab: Lab 1 and Lab 2

Lab record and screenshots for the Data Structures lab (26CS3IPDST, Semester 3), BMS College of Engineering.

**Student:** Punith C (1BF25CS196) | **Batch:** 2 | **Language:** C | **IDE:** Code::Blocks

## What is in this repository

| File / folder | What it contains |
|---|---|
| `DSA_Lab_1_and_2_Record.docx` | Full lab record. For each program: aim, idea in simple words, code screenshots, explanation of the code, output screenshot, explanation of the output and a correctness check. |
| `All-DSA-Screenshots/LAB-1-DSA_images/` | 44 screenshots (code and output) for Lab 1, Programs 1 to 8 |
| `All-DSA-Screenshots/LAB-2-DSA-Screenshots/` | 38 screenshots (code and output) for Lab 2, Programs 9 to 16 |
| `README.md` | This file |

Screenshot names follow the pattern `NN_ProgramName_code_partN_what_it_shows.png` or `NN_ProgramName_output_what_it_shows.png`, numbered in the same order as the record.

## Programs

### Lab 1

| No. | Program | Source file | Key idea |
|---|---|---|---|
| 1 | Stack using an array | `Stack.cpp` | LIFO: last in, first out |
| 2 | Linear Queue using an array | `queue_program.cpp` | FIFO: first in, first out |
| 3 | Circular Queue using an array | `circular_queue.cpp` | FIFO with wrap-around using `%` |
| 4 | Infix to Postfix conversion | `infix.cpp` | Operator stack and precedence |
| 5 | Postfix expression evaluation | `postfix_evaluation.cpp` | Operand stack |
| 6 | Singly Linked List | `Program4_Linked_List.c` | Nodes joined by `next` pointers, `malloc` |
| 7 | Singly Linked List: insertion and deletion | `singly_linked_list_insertion_deletion.c` | Insert or delete at first, any position or last |
| 8 | Concatenation of two linked lists | `Concatenate_Linked_Liist.c` | Last node of list 1 linked to head of list 2 |

### Lab 2

| No. | Program | Source file | Key idea |
|---|---|---|---|
| 9 | Singly Linked List: create, display, sort, reverse | `singly_linked_list.c` | Data swap sort, pointer reversal |
| 10 | Stack and Queue using a linked list | `singly_linked_list_stack_queue.c` | Stack at the head (LIFO); queue with front and rear (FIFO) |
| 11 | Doubly Linked List: insert to left, delete by value | `doubly_linked_list_operations.c` | `prev` and `next` pointers |
| 12 | Binary Search Tree: insert and traversals | `01_Binary_Search_Tree.c` | Inorder, preorder, postorder, sideways tree display |
| 13 | BST construction with y/n prompt | `BST_Construction.c` | Nodes added one at a time, preorder |
| 14 | Graph traversal using BFS | `BFS_Traversal.c` | Queue and visited array, level-by-level visit |
| 15 | Connected graph check using DFS | `DFS_Connected.c` | Recursive DFS from vertex 0 |
| 16 | Employee records: hashing with linear probing | `Employee_record_hashing_using_linear_probing.c` | `H(K) = K mod m`, next free slot on a collision |

## Sample results (from the screenshots)

- **BFS (Program 14):** 4-vertex graph with edges 0-1, 0-2, 1-3, 2-3, start vertex 0, gives `BFS Traversal: 0 1 2 3`
- **DFS (Program 15):** the same graph gives `The graph is connected.`
- **Hashing (Program 16):** table size 10, keys 1234, 2345, 3456, 4567 are stored at addresses 4, 5, 6, 7

## How to run a program

**Code::Blocks:** open the `.c` / `.cpp` file, then choose *Build and run* (F9).

**Command line (GCC):**

```bash
gcc BFS_Traversal.c -o bfs
./bfs
```

## Topics covered

Arrays · Stacks · Queues · Circular queues · Expression conversion and evaluation · Singly, doubly and concatenated linked lists · Binary Search Trees · Graph traversal (BFS, DFS) · Hashing with linear probing
