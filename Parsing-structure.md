# Parsing structure explained
This is a follow-up article that explains the structural behaviour of Skript and how elements behave in a Skript. It is advised that you read [this](https://github.com/SkriptLang/skript-parser/wiki/Pattern-matching/) article first to get a better understanding of how the pattern matching works. Skript may sometimes be very frightening to new contributors, since the parsing systems *seems* such a mess at times and it is difficult to get a hold of what is going on at which moment. This leads in contributors being scared away or only contributing to the so-called *syntax classes*, since they follow a simple and consistent path.

That's why I made this document, which will tell you as detailed as possible how Skript handles parsing lexically and structurally.

Terminology used in this document :
 * **the parsing chain** : registration time, parse time and runtime
 * **registration time** : when syntaxes are registered
 * **parse time** : when scripts are parsed, after registration time
 * **runtime** : when scripts are ran, after parse time
 * **Skript** : the Skript Spigot plugin
 * **skript-parser** : this project
 * **pattern parsing** : converting a pattern string into a pattern object
 * **application** : a piece of text written inside of a script that is meant to match a registered syntax
 * **literal** : parse time-constant, whose value can always be directly obtained from the corresponding string.
 * **variable** : similar to other languages' variables ; they are of the form `{...}`, but their precise description is not the aim of this document.
 * **conditional expression** : a boolean expression specifically made to be used as a condition. They are unlike Skript's condition in the sense that they can be used as expressions.

## The start of everything
As you have read in the [other](https://github.com/SkriptLang/skript-parser/wiki/Pattern-matching/) article, the parsing chain starts with the registration of all syntax. We will not be repeating what was already said, but the main key to remember here is that all syntax is bundled **before** the actual script is parsed. This means that all rulesets already have been defined at this point.

The parser will take in a file and will read its lines one by one. This means that each line should have a different form of syntax in it and will perform a different kind of task.

Before the parser reads the lines, they are structured into `FileElements`:
* Comments are erased from this list and will be put into `VoidElements`, essentially doing nothing.
* Multiline tokens are taken into account and their lines are merged into one `FileElement`:
```vb
on script load:
    print "Hello World, this string\
    continues at the next line"
```
* Other add-ons can participate in this process as well, allowing unique structures that would not be possible otherwise.

These elements are now ordered by **indentation**. This means that elements with lower indentation will have a higher priority. The elements that have no indentation will be loaded first. They are called **triggers** or events. These triggers are parsed in the order they occur in the file but are loaded in a different order.

## Difference between parsing and loading
As described in the previous paragraph, triggers are not parsed and loaded in the same order.

- **Parsing** is the process of matching lines of code with the registered syntax. It parses the code into structural elements (`Triggers` in this example) that can be used later to perform actions.
- **Loading** code means that you are parsing code that happens within triggers and other structural elements. Loading a trigger would mean you would parse all the lines within that trigger and transform them into structural elements. These elements can be `Sections`, `Effects` and even `Expressions`.

Parsing triggers is done in the order they occur in the file, but loading their content is done in the order specified in the syntax class (`SkriptEvent#getLoadingPriority()`).