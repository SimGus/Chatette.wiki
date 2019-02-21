Welcome to the *Chatette* wiki!

This wiki describes two things:
- how to use *Chatette*
- the *Domain Specific Language* used to make its input templates

It is **strongly** advised to know what *Natural Language Understanding* is or to have read and understood the [documentation of *Rasa NLU*](https://rasa.com/docs/nlu/) before reading this wiki.

# Introduction
*Chatette* is a Python package intended to developers of chatbots and other NLP tasks.
This script is able to generate a large number of examples from a smaller description of their contents, i.e. templates, and this, in a completely custom way. Its primary objective is to produce example sentences for *Rasa NLU*.

It is available to be downloaded and installed on [PyPI](https://pypi.org/project/chatette) or [GitHub](https://github.com/SimGus/Chatette).
The program is released under the *MIT* license (see [the license file](https://github.com/SimGus/Chatette/blob/master/LICENSE)).

A longer discussion of the purpose and future of this program can be found [here](https://github.com/SimGus/Chatette/blob/master/VISION.md). Also, a list of the changes made for each version is available [here](https://github.com/SimGus/Chatette/blob/master/CHANGELOG.md). Finally, if you want to contribute to this project, please follow the instructions and rules that can be found [here](https://github.com/SimGus/Chatette/blob/master/CONTRIBUTING.md) and [here](https://github.com/SimGus/Chatette/blob/master/CODE_OF_CONDUCT.md).

# Table of contents
- [Quickstart](https://github.com/SimGus/Chatette/wiki/Quickstart)
- [Syntax specifications](https://github.com/SimGus/Chatette/wiki/Syntax-specifications)
  - [Generation rules](https://github.com/SimGus/Chatette/wiki/Generation-rules)
  - [Units](https://github.com/SimGus/Chatette/wiki/Units)
  - [Generation modifiers](https://github.com/SimGus/Chatette/wiki/Generation-modifiers)
  - [Files organization](https://github.com/SimGus/Chatette/wiki/Files-organization)
  - [Illustrative examples](https://github.com/SimGus/Chatette/wiki/Illustrative-examples)
- [Command line interface](https://github.com/SimGus/Chatette/wiki/Command-line-interface)
- [Using *Chatette* in your own code](https://github.com/SimGus/Chatette/wiki/Using-it-inside-your-own-code)