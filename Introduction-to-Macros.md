Metaprogramming can be very useful in reducing or removing boilerplate code. However, some languages have less-than-satisfactory solutions while others have none at all. Template Haskell, for example, has several major problems (e.g. it is notoriously unstable between GHC releases, according to the [2017 State of Haskell](http://taylor.fausak.me/2017/11/15/2017-state-of-haskell-survey-results/#question-17)), and PureScript doesn't have a macro-like system in the first place.

However, by following in Lisp's footsteps and adopting a homoiconic syntax (yay, parentheses!), Axel is equipped with a simple yet powerful metaprogramming system. Unlike in most languages, Axel source code is effectively a textual representation of the corresponding abstract syntax tree (AST) that the transpiler uses to represent the program internally. Macros, then, are just functions that take lists of Axel expressions and return lists of other Axel expressions. The Axel transpiler runs these macros at compile-time, allowing for code that creates code.

_NOTE In this tutorial, `-- =>` just means "evaluates to."_

For an example of the power that macros provide us with, let's try to implement the `LambdaCase` GHC language extension as a macro ourselves.

## Installing Axel

First, we should install Axel. Install the Haskell Tool Stack from the [Stack homepage](haskellstack.org), and then run `stack install axel`.

## Quoting
_NOTE In the following examples, it is assumed that we have imported `Axel.Parse.AST` as `AST`. This can be done in Axel by including `(importq Axel.Parse.AST AST all)` in the import section of your Axel file._

First, for a brief introduction to Axel's metaprogramming abilities. Let's use the following Axel expression as our example:

``` lisp
(+ 1 2)
```

This applies the `+` function to two arguments, `1` and `2`. Internally, Axel represents this not as a function application _per se_, but rather as an s-expression (the Lisp name for a parenthesized list) containing the symbols `+`, `1`, and `2`. The cool part about this, which Axel inherits from Lisp, is that by passing the expression to the `quote` "special form," we can get that internal representation and manipulate it. For example:

``` lisp
(quote (+ 1 2)) -- => (AST.SExpression [(AST.Symbol "+") (AST.LiteralInt 1) (AST.LiteralInt 2)])
```

You can quote any expression you'd like:

``` lisp
(quote 1) -- => (AST.LiteralInt 1)
(quote "test") -- => (AST.LiteralString "test")
```

You can even quote another application of `quote`:

``` lisp
(quote (quote 1)) -- (AST.SExpression [(AST.Symbol "quote") (AST.LiteralInt 1)])
```

Once we have the quoted form of an expression, we can manipulate it like any other data structure, like so:

``` lisp
(case (quote (+ 1 2))
  ((AST.SExpression sexp) (AST.SExpression (reverse sexp))))
-- => (AST.SExpression [(AST.LiteralInt 2) (AST.LiteralInt 1) (AST.Symbol "+")])
```

This actually turns out to be pretty common when making a Lisp program, so Axel supports some special syntax for it. The apostrophe character (`'`) before an Axel expression will cause it to be quoted automatically.

``` lisp
'(1 2 3)
-- is equivalent to
(quote (1 2 3))
```

## Macros

Now, let's get some practice with manipulating Axel expressions.

Let's define a function, `backwards`, to reverse whatever Axel expression we pass in. Defining a function in Axel is just like how you'd do it in Haskell. The `::` operator allows you to create top-level type signatures, and the `=` operator is how you pattern-match on a function's arguments and give it a body. For example:

``` lisp
(:: backwards (-> AST.Expression AST.Expression)) -- It will take an Axel expression & return an Axel expression
(= backwards (expression)
```

Now, an Axel `Expression` can be one of several cases: `LiteralChar Char`, `LiteralInt Int`, `LiteralString String`, `SExpression [Expression]`, or `Symbol String`. The only thing we can reverse here is an `SExpression`, so let's return the input unchanged for all other cases. (The `case` expression works just like Haskell's.)

``` lisp
   (case expression
     ((AST.LiteralChar _) expression)
     ((AST.LiteralInt _) expression)
     ((AST.LiteralString _) expression)
     ((AST.Symbol _) expression)
```

For the case that we're passed an `SExpression`, however, let's extract the list of `Expression`s inside it and reverse it. We'll have to wrap the new list in an `SExpression`, since our function expects an `Expression` to be returned.

``` lisp
     ((AST.SExpression expressions) (AST.SExpression (reverse expressions))))))
```

Now, we can run our `backwards` function. We have to quote `(+ 2 1)` when we pass it in, because otherwise it would be evaluated and `backwards` would be passed `3` (which is not what we want). Rather, we want the internal representation of `(+ 2 1)` to be passed to `backwards`, which requires a value of type `Expression`.

``` lisp
(backwards '(+ 2 1)) -- => (AST.SExpression [(AST.Symbol "+") (AST.LiteralInt 1) (AST.LiteralInt 2)])
```

When we evaluate `backwards`, we get back a new `Expression`. So, we now have the data representing our new code, but how can we actually _execute_ it to get `3`?

Macros to the rescue! Currently, `backwards` is just a plain old Axel function. But, Axel provides an alternative to normal function definition (`=`) called `macro`, and it lets us define a function that will actually be run at compile-time. Macros take a list of `Expression`s and return a list of `Expression`s. Macro calls in an Axel program are replaced by the results they return.

To see this in action, let's turn `backwards` into a macro. `macro` doesn't require a type signature to be passed, since it automatically uses the type `[Expression] -> IO [Expression]`. You'll notice that `backwards` is a partial function, since it wouldn't be able to handle being passed more than one argument. However, this isn't the worry it would usually be if this were a normal function, since errors will be thrown at compile-time and fixed before the program is actually run.

``` lisp
(macro backwards ([expression])
```

Because `backwards` will not have any side-effects, we will `return` whatever our result will be (since we need to return a value of type `IO [Expression]` rather than just `[Expression]`).

``` lisp
   (return
```

Also, we'll wrap the whole thing in a list, because (again) we're looking to return a list of `Expression`s rather than just a single `Expression`. From here, our definition is the same as before:

``` lisp
    [(case expression
      ((AST.LiteralChar _) expression)
      ((AST.LiteralInt _) expression)
      ((AST.LiteralString _) expression)
      ((AST.SExpression expressions) (AST.SExpression (reverse expressions)))
      ((AST.Symbol _) expression))])))
```

Now, if we actually call `backwards` in our code, the macro call will be "expanded" during compilation. Also, if you remember from when `backwards` was a function, we had to explicitly quote our input for it not to be evaluated. However, when passing a form to a macro, it will be automatically quoted. This helps macros remain unobtrusive and makes them feel more like first-class syntactic constructs.

To see how our macro will actually be evaluated, let's walk through it step-by-step. If the program we provide to Axel looks like this:

``` lisp
(= main ()
  (backwards ("Hello, world!" putStrLn)))
```

`backwards` will be executed as the program compiles, after which the program will look like this:

``` lisp
(= main ()
  () (putStrLn "Hello, world!"))
```

And, when the program is executed at the end of this process, the output will be, as expected:

``` lisp
"Hello, world!"
```

_NOTE To run an Axel program, you can run `axel file "<path to file>.axel"`._

Congratulations, you've created your very first macro!

## Quasiquoting

Now, let's try to create a more complicated macro and implement GHC's `LambdaCase` extension from scratch. We're going to write our macro using what we know now, and then we'll take a look at "quasiquoting" and see how it helps us make our macros more concise. Finally, we'll see it in action by using it to clean up our example.

For some context, take the following Haskell code:

``` hs
\x -> case x of
        True -> 1
        False -> 2
```

Notice that `x` is immediately passed to the `case` expression and never used again. This happens commonly enough that the `LambdaCase` extension was designed to help remove the duplication. It allows us to write the above lambda more concisely, like so:

``` hs
fnCase
  True -> 1
  False -> 2
```

So, it's a pretty simple (yet useful) syntactic transformation. If we want Axel to have the same feature, it could look like the following:

``` lisp
-- Before
(\ (x) (case x
         ((True) 1)
         ((False) 2)))

-- After
(fnCase
  ((True) 1)
  ((False) 2))
```

The rule to implement this feature is pretty simple: If you see `(fnCase <case 1, case 2, ...>)`, replace that with `(\ (<identifier>) (case <identifier> <case 1, case 2, ...>))`, where `<identifier>` is some as-of-yet unused identifier.

Let's start our macro definition like usual:

``` lisp
(macro fnCase (cases)
  undefined)
```

Now, we'll fill in the basic details, based on the discussion above. Since we want to return a list, we'll use `return` to lift our result into `IO` and then wrap our result with the `SExpression` constructor.

``` lisp
(macro fnCase (cases)
  (return [(AST.SExpression undefined)])
```

We want to fill in `undefined` with an Axel form that looks like `\ (<some identifier>) (case <some identifier> <cases>)`. Since we want to use `\` and `case` as symbols (instead of using them to refer to what they mean at runtime), we'll quote them with the `'` operator.

``` lisp
(macro fnCase (cases)
  (return [(AST.SExpression ['\ (AST.SExpression undefined)
                                (AST.SExpression ['case undefined undefined])])]))
```

Now, we need to somehow get an unused identifier that we can use as the variable in our lambda. Luckily, Axel provides the `gensym` helper function, which is designed just for this! Because `gensym` runs in the `IO` monad (`gensym` is of type `IO Expression` because the `Symbol` it creates must be unique), our code will as well.

Here, we see the `do` macro in action, which replicates the main use-cases of Haskell's `do`-notation.

``` lisp
(macro fnCase (cases)
  (do
   identifier <- AST.gensym
   (return [(AST.SExpression ['\ (AST.SExpression [identifier])
                                 (AST.SExpression ['case identifier undefined])])])))
```

And now, for the final `undefined`: the cases themselves.
The `cases` parameter of our macro is a list of `Expression`s that we want to splice directly into our output (that is, we're looking for `(case <identifier> <case 1> <case 2> <...>)` rather than `(case <identifier> (<case 1> <case 2> <...>))`). So, we can finish our macro's definition like so:

``` lisp
(macro fnCase (cases)
  (do
   identifier <- AST.gensym
   (return [(AST.SExpression ['\ (AST.SExpression [identifier])
                                 (AST.SExpression (: 'case (: identifier cases)))])])))
```

And, there we have it!

To be honest, that was a bit tedious to write, and it's not the easiest to understand. Manually constructing our `SExpression`s adds a lot of extra noise to our macro definition. Fortunately, though, there's a better way!

Meet `quasiquote`, `quote`'s big sibling. It behaves just like `quote` on normal expressions:

``` lisp
(quasiquote 1) -- => (AST.LiteralInt 1)
(quasiquote (1 2 3)) -- => (AST.SExpression [(AST.LiteralInt 1) (AST.LiteralInt 2) (AST.LiteralInt 3)])
```

However, `quasiquote` has some sidekicks that give it superpowers. If you wrap `quasiquote`'s argument with `unquote`, it will undo the quasiquotation for just that section. For example:

``` lisp
(quasiquote 1) -- => (AST.LiteralInt 1)
(quasiquote (unquote 1)) -- => 1

(quasiquote (1 (AST.LiteralInt 2) 3)) -- => (AST.SExpression [(AST.LiteralInt 1) (AST.SExpression [(AST.Symbol "AST.LiteralInt") (AST.LiteralInt 2)]) (AST.LiteralInt 3)])
(quasiquote (1 (unquote (AST.LiteralInt 2)) 3)) -- => (AST.SExpression [(AST.LiteralInt 1) (AST.LiteralInt 2) (AST.LiteralInt 3)])
```

There's also `unquoteSplicing`, which not only undoes quasiquotation but also "splices" the result directly into its enclosing s-expression. For example:

``` lisp
(quasiquote (1 (unquote (AST.SExpression [(AST.LiteralInt 2) (AST.LiteralInt 3)])))) -- => (AST.SExpression [(AST.LiteralInt 1) (AST.SExpression [(AST.LiteralInt 2) (AST.LiteralInt 3)])])
(quasiquote (1 (unquote-splicing (AST.SExpression [(AST.LiteralInt 2) (AST.LiteralInt 3)]))) -- => (AST.SExpression [(AST.LiteralInt 1) (AST.LiteralInt 2) (AST.LiteralInt 3)])
```

In effect, `quasiquote` acts as a sort of templating system for creating Axel expressions, where you selectively choose what parts should be evaluated at compile time.

One last note: quasiquoting, like quoting, is common enough that it gets special syntax. In the Axel compiler, just like how `'` automatically becomes `quote`, `quasiquote` becomes `\`` (e.g. `(quasiquote (1 2 3))` is usually written `\`(1 2 3)` instead). `unquote` can be written with a tilde (e.g. `(unquote 1)` is usually written `~1`), and `unquoteSplicing` can be written with a tilde and then an at-sign (e.g. `(unquoteSplicing (1 2 3))` is usually written `~@(1 2 3)`).

Now, we have all the building blocks we need to clean up our macro definition from earlier. Here's the original definition, for reference:

``` lisp
(macro fnCase (cases)
  (do
   identifier <- AST.gensym
   (return [(AST.SExpression ['\ (AST.SExpression [identifier])
                                 (AST.SExpression (: 'case (: identifier cases)))])]))))
```

And here's a version which uses `quasiquote`, `unquote`, and `unquoteSplicing`:

``` lisp
(macro fnCase (cases)
  (do
   identifier <- AST.gensym
   (return `(\ (~identifier)
               (case ~identifier
                     ~@cases))))))
```

Notice how the second representation closely mirrors the final output (much more so than our first try does). Also, try to figure out how we derived the second representation from the first one. While it might be difficult at first, getting the hang of quoting and quasiquoting just takes practice.

**TODO Finish tutorial**

<!--
** TODO Add more examples
** ~do~-notation
   This is an excellent example of a core syntax feature that need not be baked in to the compiler at all.
*** TODO Link to issue
** Infix Function Application
   Haskell's common use of infix operators (everything from ~Prelude.(+)~ to ~Control.Lens.(^.)~) can translate to excessive boilerplate when converted to prefix notation. For example:
   #+BEGIN_SRC haskell
1 + 2 + 3
   #+END_SRC
   becomes
   #+BEGIN_SRC lisp
(+ (+ 1 2) 3)
   #+END_SRC
   The basic implementation might not be difficult, but retaining precedence and associativity could be. That could be ignored in favor of left-to-right order, for example, but that would break a lot of existing code and add a lot of otherwise unnecessary parentheses.
*** TODO Give potential Axel implementation
* Questions
** "Quasiquote" vs "Backquote" vs "Syntax Quote"
   *TODO Elaborate*
** Variadic Arguments
   In Common Lisp, macros (like the common ~with-gensyms~) can take a variadic number of arguments through the ~&body~ keyword. The use case of requiring an unknown number of arguments would normally require wrapping them in a list (so that they become a single s-expression), but an auto-wrapping mechanism (like ~&body~) may reduce syntactic noise when calling such macros.
** Side Effects
   Should macros be able to return ~IO~ values? On the one hand, this adds great flexibility. On the other, however, it makes macro behavior nondeterministic (and has the same drawbacks as normal, impure code).
** Return Values
   Should macros return ~Expression~ s or ~[Expression]~ s? In Template Haskell, functions run at the top level must return a list of declarations while functions inside expressions, for example, must return just a single expression. Common Lisp, on the other hand, forces the return of only one value but provides the ~begin~ special form (e.g. for creating multiple top-level statements, such as function definitions).
** Reader Macros
   How important are reader macros? They /would/ grant the ability to implement many more extensions (e.g. those which modify literal syntax). However, this could add significantly more complexity. Clojure does not have user-implementable reader macros, so there's something to be said for deferring them indefinitely.
** Helper Scope
   Should macros be able to automatically access functions which do not depend on them or their consumers? Alternatively, Axel could follow Racket's approach, which has a [[http://blog.ezyang.com/2016/07/what-template-haskell-gets-wrong-and-racket-gets-right/][separate form for defining compile-time functions]].
   If there is no hard stage restriction, the advantage is a lot of extra flexibility. However, some potential drawbacks come to mind. For example, if functions require functions from external modules, that could complicate macro expansion (depending on the implementation used). Also, macros could unexpectedly break if a macro becomes used, directly or indirectly, by one of the functions it depends on (again, it is unknown how likely this situation would be in practice).
** Hygiene
   Racket and Scheme are made distinct from Clojure and Common Lisp, for example, by their "hygenic" macro system (for example, symbols inside their macros are automatically ~gensym~-ed). They also contain several features which help with the ergonomics of macro-writing, such as ~syntax-rules~. In Axel's specific case, this more complicated system will likely be more difficult to implement. So, for the sake of creating a PoC, a non-hygenic CL-esque macro system will probably come first. However, there will definitely be possibility for expansion in the future.
*** Whole-File Wrapping
    Haskell programmers make liberal use of various GHC extensions; however, in derivatives such as PureScript, these are (obviously) not all available. Have no fear, though: Axel is here! The ~UnicodeSyntax~ GHC extension could be implemented as a macro which traverses the AST and replaces any Unicode characters with the appropriate substitutions (as it would be a first-class construct in Axel, it could even be user-extensible). For another example, ~ApplicativeDo~ would similarly be a user-land extension rather than a built-in extension.
    One problem with this approach, however, is that the entire source file would be need to wrapped with the appropriate macro, like so:
    #+BEGIN_SRC lisp
(unicode-syntax
...)
    #+END_SRC
    This extra level of nesting may not be desirable, especially if multiple "extension" macros are required:
    #+BEGIN_SRC lisp
(unicode-syntax
(applicative-do
(...)))
    #+END_SRC
    One solution is to break convention and denest the bodies of these macro calls, like so:
    #+BEGIN_SRC lisp
(unicode-syntax
(applicative-do
...))
    #+END_SRC
    This may turn out to be acceptable. An alternative solution (which /would/ require a change to the compiler itself, to implement ~wrap-file~) is as follows:
    #+BEGIN_SRC lisp
(wrap-file unicode-syntax)
(wrap-file applicative-do)
...
    #+END_SRC
    This would most likely desugar to the explicit, nested example. Racket's ~#lang~ declaration, for example, takes the same approach: ~#lang <some-lang>~ at the top of a file is converted to the appropriate ~(module ...)~ call around the rest of the file's contents.
    As Axel progresses in development and usage, the answer may become clearer. (I'm sure there are plenty of other ways to do this as well, so if you have ideas of your own, /please/ don't hesitate to chime in!)
** ~defmacro~
   ~defmacro~ s contain implicit type signatures, namely ~(-> (List Expression) (List Expression))~.
*** TODO Should ~defmacro~ be automatically "variadic"?
*** TODO Should ~defmacro~'s definition be anaphoric (e.g. have a predefined ~exprs~ argument)? Maybe that's the automatic argument name if none is provided, but that would remove the ability to define point-free macros.
** Unique Identifier Names
   *TODO Should macros run inside ~IO~ so that they can generate random identifiers (via a ~gensym~ helper function)?*
-->
