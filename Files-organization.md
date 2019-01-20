# Input file(s)
The organization of template files for *Chatette* is very permissive.

First, as we said, template files don't need to have a specific extension, as long as they contain text. This being said, all the [examples present on this repo](https://github.com/SimGus/Chatette/tree/master/examples) use the extension `.chatette`.

After that, we need to define which files should be created and how they should be organized in order for the program to work.
Once again, this is very permissive: the simplest solution is to put all your unit declarations in whatever order in just one file and execute *Chatette* on that file. If some templates or unit declarations are incorrect, errors will be printed on the error output of the terminal (`stderr`); warnings will be printed on `stdout`.

We will call the file on which *Chatette* is executed the *master file* (or *main file*).

Obviously, as you keep adding intents and templates, this master file will grow to a point it gets very hard to work with and find things inside it.
For this reason, it is possible to break the whole master file into multiple files. To be exact, you can take any number of unit declarations out of the master file and put them in another file. To have the same behavior as before, you would then need to include that file back into the master file (at any point inside it). When parsing a file and encountering a file inclusion, the parser will stop reading the current file, parse the included file and come back to finish off the parsing of the first file.
It is worth noting that it is even possible to include files into included files (and so on), making any "file inclusion tree" possible, with the root always being the master file.

As explained earlier, a file is included by using an unindented line that starts with a pipe symbol `|` and is followed by the path to the included file relative to the master file.
E.g. `|included/included-file.chatette`.

A usual way of organizing files is to have the intents inside the master file, and other files for aliases and slots (or even several files for aliases that belong together and several files for slots that belong together).

# Output file(s)
After the program has been executed on correct template files, output files should have been generated. The outputs will be placed by default in a directory called  `output` (unless you specified otherwise). The training examples will be in a sub-directory called `train`, while the testing examples (if any) will be found in a sub-directory called `test`. If there are more than 10'000 training examples (resp. test examples), several output files will be created, each containing at most 10'000 examples. Those files will be named `output.X.json` (or `.jsonl` with the `jsonl` adapter), where `X` is a number.

*****
If you read this wiki in order, you should now be able to make your own template files.

You can find some illustrative examples on [this page](https://github.com/SimGus/Chatette/wiki/Illustrative-examples) or [in the repository](https://github.com/SimGus/Chatette/tree/master/examples), and learn about the command line interface of the program [here](https://github.com/SimGus/Chatette/wiki/Command-line-interface).