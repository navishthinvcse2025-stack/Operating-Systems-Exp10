# Exp10 - Paging Technique

## Aim

To implement the Paging Technique and perform logical-to-physical address translation in memory management.

## Programs

1. Paging Technique using C
2. Paging Technique using Shell Script

## C Compilation

gcc paging.c -o paging

./paging

## Shell Execution

chmod +x paging.sh

./paging.sh

## Sample Input

Page Size = 100
Number of Pages = 4

Page 0 -> Frame 5
Page 1 -> Frame 2
Page 2 -> Frame 8
Page 3 -> Frame 1

Logical Address = 250

## Sample Output

Page Number : 2
Offset : 50
Frame Number : 8
Physical Address : 850

## Result

The Paging Technique was successfully implemented using C programming and Shell scripting, and the logical address was translated into a physical address.