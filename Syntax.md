The first thing you'll notice about a programming language is its syntax. Sometimes, syntax design is merely an aesthetic decision. In the case of languages like Lisp, however, it can hint at underlying semantics. Lisp programs are generally composed of S-expressions and are recognizable by their heavy use of parentheses (naturally leading to the joke, "LISP: Lots of Irritating, Silly Parentheses"). For example:

``` lisp
(define (foo bar)
  (+ 1 bar))
```

However, have no fear: While the parentheses might seem strange at first, experienced Lispers attest that the parentheses become unnoticeable over time.

_NOTE In this reference, -- => just means "evaluates to."_

While Axel may look like Lisp on first glance, it also aims to remain close to Haskell where possible. For example, list literals are constructed with square brackets, like so:

``` lisp
(reverse [1 2 3 4]) -- In Haskell: reverse [1, 2, 3, 4]
```

When defining macros, it may be helpful to note that list literals defined with `[` and `]` desugar to the `list` special form, like so:

``` lisp
[1 2 3 4] -- => (list 1 2 3 4)
```

One syntactic feature that Axel does borrow from the Lisp family is allowing alternatives to parentheses. Scheme and Racket, for example, treat `[` and `]` exactly the same as `(` and `)`, respectively. Because we've just learned that `[]` are reserved characters in Axel, `{` and `}` are used instead ([Discussion](/axellang/axel/issues/10)). This helps with readability and draws attention to certain forms, such as bindings in `let` expressions:

``` lisp
-- With parentheses only
(let ((a 1)
      (b 2))
  (+ a b))

-- With alternative brackets
(let ({a 1}
      {b 2})
  (+ a b))
```

Haskell represents the unit type and value as `()` (e.g. `main :: IO ()`). However, to remain consistent, Axel treats `()` like an empty s-expression rather than specifically interpreting it to mean unit. Have no fear, though, since Axel adopts PureScript's approach and converts `Unit` (for the type) and `unit` (for the value) into `()` in the transpiled Haskell output ([Discussion](/axellang/axel/issues/11)).

Axel shares Haskell's comment single-line syntax (e.g. `-- This is a single-line comment`)

Identifier names must be valid Haskell identifiers. However, `kebab-case` identifiers might be automatically converted to `camelCase` ([Discussion](/axellang/axel/issues/12)).

Unlike in dynamically-typed Lisps, Axel's operators are non-variadic and have fixed arities (for example, `+` takes two arguments, no more and no less). However, a macro to allow infix syntax is planned ([Discussion](/axellang/axel/issues/13)).

Since Axel inherits Haskell's semantics, functions with no arguments (i.e. normal values) do not actually need to be surrounded with parentheses (nor is it an error for them to be surrounded by multiple). For example, `(((getLine)))` is exactly equivalent to `getLine`, owing to the lack of a distinction between functions and other values in Haskell.

Haskell is quite liberal when it comes to identifier naming ([examples](https://hackage.haskell.org/package/lens-4.15.4/docs/Control-Lens-Operators.html)). The quote character `'`, for example, is commonly appended to the end of identifiers (e.g. `foo'`, pronounced "foo prime"). Unfortunately, `'` is used in Axel as the quotation operator (e.g. `'foo`, which evaluates to `Symbol "foo"`). So, a possible ambiguity arises, such as in:

``` lisp
   (foo'(bar))
```

This could reasonably be interpreted as `foo' (bar)` or `foo '(bar)`, which vary dramatically in terms of meaning. Common Lisp resolves the ambiguity by favoring the first interpretation (i.e. prioritizing identifier naming), while Racket and Clojure choose instead to favor the second (i.e. by prioritizing quotation).
Axel's current parser prefers the first interpretation, but that may change in the future.

Lambda literals are constructed like so ([Discussion](/axellang/axel/issues/14)):

``` lisp
(\ (arg1 arg2 ...) body) -- In Haskell: \arg1 arg2 ... -> body
```

While Axel generally aims to stay closer to Haskell's syntax than those of traditional Lisps, the quote character `'` is used often enough in Axel (i.e. as part of identifier names and as the quotation operator) that it is not repurposed to indicate a character. Several Lisps, such as Common Lisp and Racket, use `#\<char>` to represent character literals (e.g. `'x'` in C would become `#\x` in Common Lisp). While Clojure reduces the syntax overhead by only requiring the slash (e.g. `\x` instead of `#\x`), the `\` character is already used to construct lambdas. As such, Axel chooses to use the `#\<char>` syntax to represent character literals ([Discussion](/axellang/axel/issues/15)). For example:

``` lisp
#\a -- In Haskell: 'a'
```

`do`-notation ([Discussion](/axellang/axel/issues/16)), list comprehensions, and ranges are examples of Axel syntax that, while baked into Haskell, are just macros in Axel.

Also, Haskell's common use of infix operators (everything from `Prelude.(+)` to `Control.Lens.(^.)`) can translate to excessive boilerplate when converted to prefix notation. For example the Haskell and Axel versions of the following expression:

``` hs
-- Haskell
1 + 2 + 3
```

``` lisp
-- Axel
(+ 1 (+ 2 3))
```

Infix operators are a common sight in Haskell (e.g. `<$>` instead of `fmap`) and can aid readability significantly in idiomatic Haskell code<sup><i>[citation needed]</i></sup>. Since we're looking to make a syntactic transformation here, a macro is the tool we're looking for. An infix macro will be part of Axel's standard library once it has been implemented ([Discussion](/axellang/axel/issues/13)).

Idiom brackets are a proposed mechanism to improve the ergonomics of working with applicative functors. An idiom bracket macro will likely be part of Axel's standard library once it has been implemented ([Discussion](/axellang/axel/issues/17)).