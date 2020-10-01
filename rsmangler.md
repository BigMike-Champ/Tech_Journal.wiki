We used this to mangle the list of words we got from the site. To mangle this means that we went and proceeded to generate a bunch of passwords from the list.

## Example syntax:

* rsmangler -m 9 -x 12 --file [file of words] --output [mangled file] 

## Flags here:
* -m Min length of mangle
* -x max length of mangled word
* --file file to mangle
* --output file that contains mangled words