# The parsing process in Skript

Skript is very unique when it comes to its parsing approach. The language is regulative: this means that all parsable items are regulated by the parser itself. This is done during a __registration process__ where all possible and accepted input is bundled to define the __syntax__ of the parser.
For my developers, this is a huge pain point, because there is no ability to customize this syntax unless you are doing it in Java. The huge benefit is that it maintains the simplicity and accessibility we want to guarantee in this project.

Later on, this syntax is applied to a file to construct the actions of the program. A set of rules defines how we divide the file lexically and how we parse it into a cluster of actions that perform their respective tasks. Indentation plays a huge role here and the language allows developers to define and alter these rulesets easily.

We will discuss all these points more in-depth in this category, where you can find all pages and articles related to the parsing process in Skript.

### Matching lines of code with patterns
[[The parsing approach]]