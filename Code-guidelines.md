The root folder of Deadbeef sources (git) contains `.clang-format` configuration file, which should help to format the code to the common style.

You can apply it to individual file by running the command `clang-format -style=file -i file.c`

Aside of that, please try to follow the following principles:

* Follow the __existing style of a file__ as much as possible
* __4 spaces__ for indentation (mandatory)
* Prefer the __opening { on the same line__, e.g. ```void my_function (void) {```
* Use __(void)__ instead of empty argument list
* Space before ( is better than no space, including functions, e.g. __```int main (void)```__
* __Don't__ do this ```( void )```
* Align pointer asterisks to the right, e.g. __```int *value;```__
* Avoid trailing line-breaks and trailing spaces
