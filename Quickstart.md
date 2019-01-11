In this guide, we will summarize the use of *Chatette* to generate examples from a set of templates.

# Required steps
In order to use *Chatette*, you will first need to install it.
You can either install it from [PyPI](https://pypi.org/project/chatette/) or clone the [github repository](https://github.com/SimGus/Chatette/). Refer to the [README](https://github.com/SimGus/Chatette/blob/master/README.md) if you need more information to do that.

Then, you will need to write one or several template files, that will be parsed and interpreted by *Chatette*.

Finally, you will want to run *Chatette* onto those files to generate output file(s) which will contain a set of examples corresponding to the descriptions provided in the template files.
If you need custom or more powerful capabilities, you can use parts of the *Chatette* module within your own Python programs.

This page will quickly describe how to do each step (except for the use of parts in your own scripts). A more complete documentation for each of those steps is available in this wiki.

# Writing template files
A template file is simply a file containing text written in a certain format in your file system. Even though all the examples you will find in this repository are in file ending with `.chatette`, a specific file extension is not mandatory.

Each line of the file can be one of 4 types:
1. **Empty lines and comments**

   Empty lines are lines that contain no characters or only whitespaces.
   Comment lines begin with a double slash `//`, possibly preceded by any number of whitespace characters (spaces and/or tabs).

   Those lines are ignored by the parser.
   A comment can also be put at the end of another line. The part following the double slash will be ignored by the parser.

2. **Unit declaration initiator**

   Those lines are not indented and mark the start of a unit. They start with a special character, depending on the type of unit that is being declared. Those special characters are `%`, `@` and `~`.
   This special character is then directly followed by a set of unicode characters surrounded by opening and closing square brackets (`[` and `]`).
   This can in turn sometimes be followed by a text surrounded by parentheses.

   We explain in the next subsection what units are and which different unit exist.

3. **Unit declaration content**

   They are the content of a unit declaration.
   One declaration can have several lines of content. The indentation of those lines must be coherent. In other words, for a declaration to be valid, all its contents must be indented in the same way. Different indentations can be used for different declarations, even though this is not advised for clarity purposes.

4. **Inclusion of another file**

   Those lines tell the parser to include another file at this place. They begin with a pipe symbol `|` (no indentation allowed), followed by the path for the file. The path is relative to the template file on which the script was ran (i.e. the "master" file).

   Each line defines a generation rule for the current unit being declaration. These rules will also be referred to as *templates*.

A template file thus conforms to the following skeleton:
```
// comment
%[DECLARATION1](something)
   RULE1
   RULE2

@[DECLARATION2]
  RULE1
  RULE2 // comment
  RULE3
~[DECLARATION3] //comment
   RULE1
```

## Units
A unit is a set of generation rules which can be used in other rules by referring to them.
To be able to refer to a unit, it must have been defined somewhere in the file(s) being used as templates (not necessarily before it is used).
A unit definition is made of 2 parts:
- a declaration, on one line (cf. above)
- a content, on one or several lines (cf. above)

The declaration line contains information about the unit that is being defined. Some of this information is mandatory and should always be present in the declaration, while other pieces of information are optional.

The mandatory information in the declarations is:
- the type of unit being declared, which is noted by which special character the line starts,
- a name (as a string) to refer to this unit, which can contain any characters (including whitespaces) except special characters (unless they are escaped using a backslash `\`).

The optional information and how to declare it will be discussed below.

The second part of a unit definition is the set of generation rules it contains. A rule describes how a certain unit may be generated.

A rule can (but does not have to) contain one or any number of any of the following things:
- one or several words, separated by whitespaces (or tabs);
- a group of words, which is surrounded by square brackets (`[` and `]`), and to which we can add special modifiers (described below);
- a unit reference, which is done by writing the special character for the type of unit referenced, and then the unit's name surrounded by brackets (and possibly modifiers within the brackets as well);
- a choice, which tells the generator to choose one of the rules within the choice and replace the choice with it. It is denoted by curly braces `{` and `}` and the different possibilities are separated by slashes `/`.

### Types of units
#### Intent
Intents are entry points of the generator in the template file, which means there must be at least one intent in the template file(s) in order to have a non-empty example generation.

Defining an intent comes down to saying:
> I want *Chatette* to generate *X* examples denoted as having the intent *Y*.

After an intent declaration, we can thus give the number of examples that should be generated. If no number is given, *Chatette* will generate all possible examples.

Here is an example of a simple intent definition:
```
%[greeting](2)
   hello
   hi
   Hi!
```

#### Alias
An alias simply represents a set of generation rules, which can be used within other rules. An alias could for example be a list of synonyms that can be used interchangeably in generated examples.

Here is an example of a simple alias definition:
```
~[FOSS]
   FOSS
   Free and Open-Source Software
   free and open-source software
   libre and open-source software
```

Referring to this example inside another rule would thus for instance be done the following way:
```
I like ~[FOSS] a lot
```

#### Slot
A slot in a generation rule represents what *Rasa NLU* calls an entity, i.e. a finite set of values for a particular variable for which different values mean different things.
We will sometimes refer to slots as entities.

Here is an example of a simple slot definition.
```
@[operating system]
   Linux
   Windows
   macOS
   FreeBSD/OpenBSD
```

Referring to this slot in other rules would for instance be done as follows:
```
I use @[operating system].
```

### Modifiers
For both unit declarations and references, we can add modifiers to change the behavior of the generator when it encounters the declaration or reference.
We will describe the most useful ones in this section. Other ones exist and are explain in this wiki.

#### Usable with both declarations and references
- **Case generation**: this tells the generator to randomly choose between a leading uppercase or lowercase letter for the first letter of the unit or reference on generation. This modifier is denoted by an ampersand `&` placed *before* the name of the unit in the brackets.

#### Usable only with references
- **Random generation**: adding a question mark `?` right before the closing bracket of a reference, a word group or a choice, tells the generator to randomly decide whether it should ignore this reference/word group/choice or not. You can put an identifier for this random generation right after the question mark; every reference/word group/choice that has this identifier for its random generation will be generated together or will not be generated at all (rather than some of them being generated and other not).

#### Usable only with declarations
- **Variation naming**: adding a hashtag followed by a certain name tells the parser that you are making a flavor of a unit. This unit flavor can be referenced in rules as a normal unit, but you can also reference the unit without flavor, which will refer to all the flavors of that unit. It is usually done to make a singular and a plural flavor of the same alias, and use the unit without flavor in places where singular or plural doesn't matter.

# Executing *Chatette*
To run *Chatette* on a template file, simply run the following command:
```sh
python -m chatette <path-to-template-file>
```
The generated examples will be put in a newly created file in `output/training/output.json` (or several files in the same folder if the output is really large). If you want the output to be put somewhere else, run the following command:
```sh
python -m chatette <path-to-template-file> -o <path-to-output-directory>
```

Other flags are available and are described in this wiki.