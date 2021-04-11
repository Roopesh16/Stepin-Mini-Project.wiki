# Implementation

This folder contains two files i.e, **src** and **inc**.

1. **inc** - This contains the sudoku.h header file created for the program. This header file contains 3 user-defined functions prototypes:- 

   * **safeSudoku** - This function checks whether the value entered in the sudoku is valid or not. In sudoku each row and column must contain a number **once**, to check that we apply this function. Also within that 3X3 square in which number is inputted.

   * **solveSudoku** - This function solves the sudoku, by first checking whether it is safe to enter using the safeSudoku() function, hen it calls itself, until all the empty spaces (represented by 0).

   * **printSudoku** - This function prints the solved Sudoku.

2. **src** - This contains the source file, i.e., the main function of the program and all 3 function definitions. The main program contains the sample sudoku and takes input from the user and call the solveSudoku function and if the solution exists, prints using printSudoku, else print **no solution**.
