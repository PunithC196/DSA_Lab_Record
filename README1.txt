================================================================================
            DATA STRUCTURES AND ALGORITHMS (DSA) - LABORATORY RECORD
================================================================================

Course       : Data Structures (26CS3IPDST), Semester 3
Institution  : BMS College of Engineering, Bengaluru
Student      : Punith C
USN          : 1BF25CS196
Batch        : 2
Language     : C
IDE / Tool   : Code::Blocks (GCC compiler)


--------------------------------------------------------------------------------
1. ABOUT THIS REPOSITORY
--------------------------------------------------------------------------------

This repository contains my laboratory work for the Data Structures and
Algorithms course. Every lab program was written in C, compiled and run in
Code::Blocks, and recorded with screenshots of the source code and of the
program output.

The main lab record (a Word document) explains each program in simple
language so that anyone, even a beginner, can follow how the code works
and why the output is correct.


--------------------------------------------------------------------------------
2. REPOSITORY STRUCTURE
--------------------------------------------------------------------------------

  DSA-Lab/
  |
  |-- README.txt                      This file
  |-- README.md                       Same overview, formatted for GitHub
  |-- DSA_Lab_1_and_2_Record.docx     Complete lab record (all programs)
  |
  `-- All-DSA-Screenshots/
        |-- LAB-1-DSA_images/         Code and output screenshots, Lab 1
        `-- LAB-2-DSA-Screenshots/    Code and output screenshots, Lab 2

New labs are added as new screenshot folders (for example LAB-3-...) and
as new program sections in the lab record.


--------------------------------------------------------------------------------
3. WHAT THE LAB RECORD CONTAINS
--------------------------------------------------------------------------------

Every program in the record follows the same structure:

  1. Aim                  - What the program is meant to do
  2. Idea in simple words - The concept explained with an everyday example
  3. Source code          - Screenshots of the code with numbered captions
  4. Code explanation     - What each part / function of the code does
  5. Output               - Screenshot of the program running
  6. Output explanation   - Step-by-step reasoning of why the output is
                            correct (with trace tables where useful)
  7. Check                - Final verdict, plus small points to improve

The record also includes:
  - A student information table (name, USN, batch, dates of execution)
  - A "Programs at a glance" table listing every program
  - An "Overall Check Summary" table for all programs
  - A conclusion for each laboratory


--------------------------------------------------------------------------------
4. TOPICS COVERED
--------------------------------------------------------------------------------

  Linear data structures
    - Stack using arrays
    - Linear queue and circular queue using arrays
    - Applications of stacks (infix to postfix, postfix evaluation)

  Linked lists
    - Singly linked list (create, insert, delete, display)
    - Sorting, reversing and concatenating linked lists
    - Stack and queue implemented with linked lists
    - Doubly linked list

  Trees
    - Binary Search Tree (insertion and traversals:
      inorder, preorder, postorder)

  Graphs
    - Breadth First Search (BFS) traversal
    - Depth First Search (DFS) and connectivity check

  Hashing
    - Hash table with hash function H(K) = K mod m
    - Collision resolution using linear probing

The full list of programs with their source file names is in the
"Programs at a glance" table at the start of the lab record.


--------------------------------------------------------------------------------
5. SCREENSHOT NAMING CONVENTION
--------------------------------------------------------------------------------

All screenshots are numbered in the same order as the lab record, so they
are easy to match with the document.

  Format : NN_ProgramName_code_partN_short_description.png
           NN_ProgramName_output_short_description.png

  Example: 29_BFSTraversal_code_part1_includes_arrays_input_and_start_vertex_check.png
           31_BFSTraversal_output_4_vertices_start_0_traversal_0123.png

  NN           - Serial number within the lab folder
  ProgramName  - Short name of the program
  code / output- Whether the image shows source code or program output
  partN        - Order of the code screenshots when the code is long


--------------------------------------------------------------------------------
6. HOW TO RUN THE PROGRAMS
--------------------------------------------------------------------------------

  Option A - Code::Blocks
    1. Open the .c or .cpp file in Code::Blocks.
    2. Click "Build and run" (or press F9).
    3. Enter the inputs when the program asks for them.

  Option B - Command line (GCC)
    gcc program_name.c -o program_name
    ./program_name              (Linux / macOS)
    program_name.exe            (Windows)

  All programs use only the standard C library (stdio.h, stdlib.h,
  string.h), so no extra installation is needed.


--------------------------------------------------------------------------------
7. HOW TO READ THIS RECORD
--------------------------------------------------------------------------------

  - Start with the "Programs at a glance" table to see all programs.
  - For any program, read the "Idea in simple words" first, then look at
    the code screenshots together with the code explanation.
  - Compare the output screenshot with the output explanation to see why
    the result is correct.
  - The "Check" section at the end of each program lists small
    limitations, which are useful points for viva preparation.


--------------------------------------------------------------------------------
8. NOTES
--------------------------------------------------------------------------------

  - Screenshot captions include the date and time each screenshot was
    taken, read from the Windows clock in the screenshot.
  - The execution time shown in the output screens is mostly the time
    spent waiting for keyboard input, not the actual running time.
  - This work is submitted for academic purposes. Please use it for
    learning and reference, not for direct copying.


--------------------------------------------------------------------------------
9. AUTHOR
--------------------------------------------------------------------------------

  Punith C
  USN : 1BF25CS196
  Department of Computer Science and Engineering
  BMS College of Engineering, Bengaluru

================================================================================
