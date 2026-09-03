# 02 — Variables

## Declaring and reading a variable

```bash
myname="Hallo"
echo $myname
```
`myname` is a variable. To print its *value*, prefix it with `$` — without the `$`, Bash treats `myname` as plain text, not a variable reference.

## Quotes matter

```bash
echo "hey my name is $myname"
```
Inside **double quotes**, Bash expands `$myname` into its value. Inside **single quotes**, no expansion happens — everything is printed literally, `$myname` and all.

## Command substitution

```bash
com=$(pwd)
echo $com
```
`$(command)` runs `command` and stores its output in a variable — here, `com` holds the current working directory.

```bash
now=$(date)
echo "The system time & date is: $now"
```
Same idea — captures the output of `date` into `now`.

## Built-in environment variables

```bash
echo $HOME
```
`HOME` is one of several variables Bash provides automatically (others: `USER`, `PATH`, `PWD`) — no need to declare them yourself.
