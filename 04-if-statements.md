# 04 — If Statements

## Basic if

```bash
num=10
if [ $num -eq 10 ]
then
	echo "Condition True"
fi
```
Runs the `echo` only if the condition inside `[ ]` is true. No `else` needed if you don't care about the false case.

## If-else

```bash
num=10
if [ $num -eq 10 ]
then
	echo "Condition True"
else
	echo "Condition not true"
fi
```
`else` runs when the condition is false.

## Using -ne (not equal)

```bash
num=10
if [ $num -ne 10 ]
then
	echo "Condition True"
else
	echo "Condition not true"
fi
```
`num` is 10, so `$num -ne 10` is false → this prints `Condition not true`.

## Comparison operators (numeric)

| Operator | Meaning |
|----------|---------|
| `-eq`    | equal to |
| `-ne`    | not equal to |
| `-gt`    | greater than |
| `-ge`    | greater than or equal to |
| `-lt`    | less than |
| `-le`    | less than or equal to |

Run `man test` to see the full list — these all come from the `test` command, which `[ ]` is shorthand for.

## File test

```bash
if [ -f ~/myfile ]
then
	echo "File exists"
else
	echo "File not exists"
fi
```
`-f` checks whether a regular file exists at that path. (Other common flags: `-d` for directory, `-e` for "exists at all" regardless of type.)

## Checking if a command is installed, installing it if not

```bash
command=htop
if command -v $command
then
	echo "$command available, let's run it.."
	$command
else
	echo "$command not available, Installing.."
	sudo apt update && sudo apt install -y $command
	$command
fi
```
`command -v $command` checks if `htop` exists on the system and prints its path if found — its exit status (0 = found, non-zero = not found) is what the `if` actually tests, not the printed output. If missing, install it with `apt`, then run it either way.
