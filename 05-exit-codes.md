# 05 — Exit Codes

## What exit codes mean

Exit code `0` means success. Codes `1`–`255` mean some kind of error — which number you get depends on the program (could be a missing file, a permissions issue, etc.).

## Checking `$?` after a command

```bash
#!/bin/bash
package=htop
sudo apt install -y $package >> package_install_result.log
if [ $? -eq 0 ]
then
	echo "Installation successful"
	echo "command avilable here"
	which $package
else
	echo "$package installation failed"
fi
```
`$?` holds the exit code of the **last command that ran** — here, the `apt install`. `>>` appends the install output to `package_install_result.log` instead of printing it to the terminal. If the install succeeded (`$? -eq 0`), the script confirms it and shows where the binary lives with `which`; otherwise it reports failure.

One thing to watch: `$?` only reflects the *immediately preceding* command, so if you add another command between `apt install` and the `if`, you'd be checking the wrong exit code.
