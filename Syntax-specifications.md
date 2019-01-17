# Overview
The Domain Specific Language (*DSL*) used to make templates within *Chatette* is heavily influenced by the DSL of the prior close project [*Chatito*](https://github.com/rodrigopivi/Chatito). Specifically, it is very close to *Chatito* 2.1.x's DSL, when its target is *Rasa NLU*.

The current aim of the project is to stay as interoperable as possible with *Chatito*: *Chatette*'s DSL should stay a "superset" of *Chatito*'s. In other words, a template file intended for *Chatito* should be usable seemlessly with *Chatette* (not the other way around).

We will here describe the DSL used with *Chatette*.
If you need the specifications for the DSL used with versions prior to *Chatette* 1.3.1, please refer to [this file](https://github.com/SimGus/Chatette/blob/master/syntax-specs.md).
If you need to know about *Chatito*'s DSL, you can find its syntax specifications on its repository.

# Structure of a template file
The templates that are used as inputs for *Chatette* are always text files. We will refer to them as "template files".
Even though the template files you can find in the [examples](https://github.com/SimGus/Chatette/tree/master/examples) all have the extension `.chatette`, no extension is required.


