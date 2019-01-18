As was explained in the [syntax specifications](https://github.com/SimGus/Chatette/wiki/Syntax-specifications), generation rules, also called "templates", make up the contents of a unit description.
We explain here what they are and how to use them.

# Definition
A generation rule is a rule that is part of a unit declaration.
It is parsed by the parser and used by the generator to generate a string or a set of strings.

A generation rule is actually a sequence of *rule contents* or *sub-rules*. A rule cannot be made of less than one sub-rule. A sub-rule can thus be seen as a smaller rule that is able to generate a string or a set of strings as well.

Generating a string from a rule simply corresponds to using each of its sub-rule to generate a string, and joining the resulting strings together.