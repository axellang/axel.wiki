# Why Use Axel...

## ... Instead of Haskell?

Axel is very similar to Haskell! If you ignore Axel's metaprogramming facilities, Axel files should be drop-in replacements for Haskell files. Just change the [[syntax from Haskell to Axel|Syntax Reference]] (which usually means just adding parentheses or curly braces), and you're done! No semantic changes required – one of Axel's goals is to stay as true to (and compatible with) Haskell as possible.

However, Axel and its Lisp-inspired syntax really shines when you take advantage of [[macros|Introduction to Macros]]. Now, you can easily extend your programs' syntax in ways that would otherwise require Template Haskell or compiler extensions! For example, it's trivial to implement GHC's `LambdaCase` extension as a macro (see [[Introduction to Macros]] for a guided tutorial on how to do so). Even Axel's version of `do`-notation is a macro from the Axel Prelude; no hardwired syntax necessary!

## ... Instead of Another Lisp?

### TODO