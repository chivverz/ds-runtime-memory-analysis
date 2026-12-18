# Data Structures Analysis & Course Catalog Sorter

Comparative run-time and memory analysis of **Vector**, **Hash Table** (separate chaining), and **Binary Search Tree (BST)** structures for academic advising records, documenting the design and trade-offs behind alphanumeric course catalog sorting. All loaders normalize CSV course records, reject duplicate course IDs, validate prerequisites after reading the full file, and clear partial data on validation errors.

## Artifacts
- **[Pseudocode](PSEUDOCODE.md)** — Vector, Hash Table, Binary Search Tree, and advising menu pseudocode.
- **[Data Structures Run-Time & Memory Analysis](DATA_STRUCTURES_ANALYSIS.md)** — Line-by-line loading cost charts, memory evaluation, trade-offs for advisor tasks, and BST vs. Hash Table recommendation.

## Reflection

### What was the problem you were solving in the projects for this course?
The projects focused on building a reliable academic advising tool that reads course catalog records from a CSV file, validates data integrity (such as formatting, duplicate course IDs, and missing prerequisites), allows advisors to look up individual courses with their prerequisite titles, and prints the entire course list in ascending alphanumeric order.

### How did you approach the problem? Consider why data structures are important to understand.
I designed pseudocode for a Vector, a Hash Table with separate chaining, and a Binary Search Tree, analyzing their time complexity and memory overhead. This revealed trade-offs: Hash Tables offer fast average lookups but need extra sorting when printing, while Binary Search Trees maintain sorted order with $O(n)$ in-order traversal and support $O(\log n)$ average lookups.

### How did you overcome any roadblocks you encountered while going through the activities or project?
Early versions revealed issues I fixed: missing duplicate course ID checks (BST insert replaced entries silently), runtime tables summarized steps instead of detailing line-by-line costs with `validCourseNumbers`, insufficient discussion on memory trade-offs, and a weak BST vs. hash table comparison lacking skewed input handling. I added duplicate checks and error resets, detailed runtime tables, expanded the memory section with pros/cons, improved BST vs. hash table analysis including balancing and shuffling strategies, explicitly referenced `mergeSort` for vector and hash-table sorting, added `BREAK`s to menu cases, and included my name, course, and date in the analysis header.

### How has your work on this project expanded your approach to designing software and developing programs?
This project taught me to prioritize evaluating algorithmic trade-offs through pseudocode, execution counts, and complexity analysis before writing any C++ code.

### How has your work on this project evolved the way you write programs that are maintainable, readable, and adaptable?
Separating data loading, search, sorting, and the menu simplified debugging. Adding defensive checks—like disabling menu options until data loads, clearing state on errors, and explicitly referencing sorting algorithms—makes the code cleaner, safer against bad input, and easier to adapt.

---
*Developed as part of Computer Science coursework.*
