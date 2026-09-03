# 07 — For Loops

```bash
#!/bin/bash

# Example 1: Iterating over a defined list of items
echo "=== Fruit List ==="
for fruit in Apfel Birne Banane
do
    echo "Fruit: $fruit"
done

# Example 2: Iterating over a range of numbers (1 to 5)
echo -e "\n=== Number Range ==="
for num in {1..5}
do
    echo "Number: $num"
done

# Example 3: C-style for loop
echo -e "\n=== C-style Counter ==="
for (( i=1; i<=3; i++ ))
do
    echo "Count: $i"
done
```
A `for` loop executes a block of commands between `do` and `done` for every item in a list or sequence. 
In standard syntax, the variable sequentially takes each item after `in`. 
Ranges use brace expansion `{1..5}` without listing items manually, and C-style `(( i=1; i<=3; i++ ))` handles numeric counters.
