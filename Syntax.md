The first thing you'll notice about a programming language is its syntax. Sometimes, syntax design is merely an aesthetic decision. In the case of languages like Lisp, however, it can hint at underlying semantics. Lisp programs are generally composed of S-expressions and are recognizable by their heavy use of parentheses (naturally leading to the joke, "LISP: Lots of Irritating, Silly Parentheses"). For example:

``` lisp
(define (foo bar)
  (+ 1 bar))
```

However, have no fear: While the parentheses might seem strange at first, experienced Lispers attest that the parentheses become unnoticeable over time.

While Axel may look like Lisp on first glance, it also aims to remain close to Haskell where possible. For example, list literals are constructed with square brackets, like so:

``` lisp
(reverse [1 2 3 4]) ;; In Haskell: reverse [1, 2, 3, 4]
```

One syntactic feature that Axel does borrow from the Lisp family is allowing alternatives to parentheses. Scheme and Racket, for example, treat `[` and `]` exactly the same as `(` and `)`, respectively. Because we've just learned that `[]` are reserved characters in Axel, `{` and `}` are used instead ([Discussion](/axellang/axel/issues/10)). This helps with readability and draws attention to certain forms, such as bindings in `let` expressions:

``` lisp
;; With parentheses only
(let ((a 1)
      (b 2))
  (+ a b))

;; With alternative brackets
(let ({a 1}
      {b 2})
  (+ a b))
```

Haskell represents the unit type and value as `()` (e.g. `main :: IO ()`). However, to remain consistent, Axel treats `()` like an empty s-expression rather than specifically interpreting it to mean unit. Have no fear, though, since Axel adopts PureScript's approach and converts `Unit` (for the type) and `unit` (for the value) into `()` in the transpiled Haskell output ([Discussion](/axellang/axel/issues/11)).

Axel shares Haskell's comment single-line syntax (e.g. `-- This is a single-line comment`)

Identifier names must be valid Haskell identifiers. However, `kebab-case` identifiers might be automatically converted to `camelCase` ([Discussion](/axellang/axel/issues/12)).

Unlike in dynamically-typed Lisps, Axel's operators are non-variadic and have fixed arities (for example, `+` takes two arguments, no more and no less). However, a macro to allow infix syntax is planned ([Discussion](/axellang/axel/issues/13)).

Since Axel inherits Haskell's semantics, functions with no arguments (i.e. normal values) do not actually need to be surrounded with parentheses (nor is it an error for them to be surrounded by multiple). For example, `(((getLine)))` is exactly equivalent to `getLine`, owing to the lack of a distinction between functions and other values in Haskell.

** Parentheses
*** TODO Given that there is no distinction between values and function application in Haskell, does that mean that ~(((get-line)))~ is just as valid as ~get-line~?
** ~:~ vs ~::~
*** TODO Talk about list constructor vs type signature syntax
** Identifier Names
   Haskell is quite liberal when it comes to identifier naming ([[https://hackage.haskell.org/package/lens-4.15.4/docs/Control-Lens-Operators.html][examples]]). The quote character (src_lisp{'}), for example, is commonly appended to the end of identifiers (e.g. src_haskell{foo'}, pronounced "foo prime"). Unfortunately, ~'~ is used in Axel as the quotation operator (e.g. src_lisp{'foo}, which creates the symbol src_lisp{foo}). So, a possible ambiguity arises, such as in:
   #+BEGIN_SRC lisp
   (foo'(bar))
   #+END_SRC
   This could reasonably be interpreted as src_lisp{(foo' (bar))} or src_lisp{(foo '(bar))}, which vary dramatically in terms of meaning. Common Lisp resolves the ambiguity by favoring the first interpretation (i.e. prioritizing identifier naming), while Racket and Clojure choose instead to favor the second (i.e. by prioritizing quotation).
   Axel's current parser prefers the first interpretation, but that may change in the future.
** Character Literals
   Axel uses src_lisp{#\<char>} to represent character literals, instead of Haskell's src_haskell{'<char>'}. While Axel generally aims to stay closer to Haskell's syntax than those of traditional Lisps, the quote character (src_haskell{'}) is used often enough in Axel (i.e. as part of identifier names and as the quotation operator) that it is not repurposed to indicate a character.
   Several Lisps, such as Common Lisp and Racket, use src_lisp{#\<char>} to represent character literals (e.g. src_c{'x'} in C would become src_lisp{#\x} in Common Lisp). While Clojure reduces the syntax overhead by only requiring the slash (e.g. src_clojure{\x} instead of src_lisp{#\x}), the src_haskell{\} character is already used for the syntax of constructing lambdas.
