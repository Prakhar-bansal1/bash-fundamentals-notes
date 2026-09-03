# 06 — While Loops

```bash
echo "Eins - Funf"
mynum=1
while [ $mynum -le 5 ]
do
	echo "$mynum"
	(( mynum++ ))
	sleep 0.5
done
```
A `while` loop keeps running the block between `do` and `done` as long as its condition stays true. Here, it prints `mynum` while it's `<= 5`, increments it with `(( mynum++ ))` (arithmetic context, no `$` needed inside `(( ))`), and pauses half a second each iteration with `sleep 0.5` before checking the condition again. Once `mynum` hits 6, the condition is false and the loop exits.
