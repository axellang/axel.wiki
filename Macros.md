**TODO**

<!--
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