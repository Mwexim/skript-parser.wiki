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

## What happens next?
We arranged the file and parsed all triggers into their respective structural elements. What happens next is the loading of all the elements inside that trigger. These elements can be `CodeSections` (like the `if`-statement) or `Effects` (like the `print`-effect). Let's our previous example and expand it a bit:
```vb
on script load:
    if 1 > 0:
        print "Correct: 1 > 0!"
    else:
        print "False: 1 <= 0!"
```
The parser will bundle this script into a structure like this:
```
Trigger
  |___ CodeSection (Condtional)
            |___ Effect (EffPrint)
  |___ CodeSection (Conditional)
            |___ Effect (EffPrint)
```
We can see a very obvious categorisation of the script in some sort of a **parse tree**. The main trigger is branched into different elements (two `Conditionals`) which branch again in an `Effect`. Note that these effects cannot branch further: only when a section is parsed, we can branch into more statements. 
The general rule of thumb is when a line is indented more than the line before, it is a branch of that line, which is probably a trigger or a section.

This means that the following process has started after we successfully parsed a trigger:
1. The content of the trigger is loaded:
   - If it is a `CodeSection`, the content of that section is loaded. This is an infinite process. There can be multiple sections nested between each other!
     Go back to step 1, but now for the parsed section.
   - If it is an `Effect`, it is parsed. This means that the line of code is parsed against all registered effects. If a match is found, the effect is initiated and stored as an **item** of the section it is in. 
     Note that triggers are essentially equal to sections. The only difference is that they are only allowed at top-level code.
2. The parsed and loaded triggers are now **broadcast** to their respective registrars.
   - A trigger cannot do anything on its own. The registrar of the trigger needs to handle it.
      - For example: `EvtScriptLoad` does something when the script is loaded. When the trigger of this event is successfully loaded, it is handled by its registrar (in this case Skript itself). The registrar adds the trigger to a list, so it can use it later. This process is called **handling the trigger**. Most of the time, the trigger is just added to a list so it can be used again later (see step 3).
3. `SkriptAddon#finishedLoading()` is called on all registered addons.
   - It's at this place that the magic happens. Remember the list of triggers we stored earlier in step 2? It's here that we'll need them.
   - What happens is that each addon can decide what they will do with the loaded trigger. In our example with `EvtScriptLoad`, Skript will run all statements in that trigger. This can be done with the *parse tree* wee stored earlier. Each element from that parse tree is essentially run until all elements have run successfully.



