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