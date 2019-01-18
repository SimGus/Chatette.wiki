As was explained in the [syntax specifications](https://github.com/SimGus/Chatette/wiki/Syntax-specifications), generation rules, also called "templates", make up the contents of a unit description.
We explain here what they are and how to use them.

# Definition
A generation rule is a rule that is part of a unit declaration.
It is parsed by the parser and used by the generator to generate a string (or a set of strings).

A generation rule is actually a sequence of a positive number of *rule contents* or *sub-rules*. A sub-rule can be seen as a smaller rule that is able to generate a string (or a set of strings) as well.

Generating a string from a rule simply corresponds to using each of its sub-rule to generate a string, and joining the resulting strings together.
There are different types of sub-rules, which are described in the following sections.

## Words
They are the simplest sub-rules there exist: the only thing they are able to generate is the word they represent.

To put a word inside a rule, simply write it, separated from other sub-rules by whitespaces or special characters. If you want to use special characters, you will need to escape them using a backslash `\` (e.g. use `\;` instead of `;`).
A sequence of words will thus generate the same sequence.

For example, the rule `hello` will generate the string `hello`, while the rule `I'm back`, made of 2 words (`I'm` and `back`), will generate `I'm back`.

## Word groups
This kind of sub-rule simply allows to put words together. If no modifiers change the behavior of a word group, the generated string will be the same as the words that are in the word group.

A word group in a rule is simply denoted using square brackets `[` and `]` around the words that make up the group.
For example, the sub-rule `[This is a word group]` will generate the string `This is a word group`; the rule `[word group] word [other word group]` will generate the string `word group word other word group`.

Obviously, word groups are not useful unless we use modifiers to change their generation behavior. Modifiers are described here<!--TODO-->.

## Unit references

## Choices