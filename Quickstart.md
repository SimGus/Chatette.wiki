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

Each line of the file can be one of 3 types:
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
- one or several words, separated by whitespaces (or tabs)
- a group of words, which is surrounded by square brackets (`[` and `]`), and to which we can add special modifiers (described below)
- a unit reference, which is done by writing the special character for the type of unit referenced, and then the unit's name surrounded by brackets (and possibly modifiers within the brackets as well)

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
   greetings
```

#### Alias

#### Slot

### Modifiers

# Running *Chatette*