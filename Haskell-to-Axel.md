## Introduction

Axel's semantics are very close to Haskell's – in fact, if you remove Axel's metaprogramming capabilities, you can think of Axel as just an alternate syntax for Haskell. In this article, we'll cover these syntactic differences, as well as explain how to easily migrate an entire Haskell project to Axel.

(For an introduction to Axel's metaprogramming system, please see [[Introduction to Macros]].)

## Function Application

Axel's syntax is modeled off of the Lisp family of programming languages. The main conceptual difference from Haskell is that Axel requires parentheses around all function calls. For example, `foo $ bar (baz quux)` translates into Axel as `(foo (bar (baz quux)))`. This extends to statements as well (e.g. `foo a = a + 1` becomes `(= foo (a) (+ a 1))`). This may seem arbitrary and weird at first, but this style allows for incredible flexibility via [[macros|Introduction to Macros]]. Because Axel programs are represented by trees of nested parentheses, they are very easy to manipulate and reshape to your heart's content.

Because all Axel programs are written in this parenthesized prefix notation, we need to translate Haskell's basic syntactic constructs (`let` blocks, `case` expressions, `import` statements, etc.) into this parenthesized style. We'll start with Axel's statement special forms (`=`, `import`, etc.) and then move on to its expression special forms (`let`, `case`, etc.).

## `--`

**Syntax:** `-- some comment`

**Transpiles into:** Nothing.

**Example:**

```
(foo bar) -- Should we be using `foo` here?
```

**Description:**

Axel's single-line comment syntax is the same as Haskell's (there is not yet any dedicated syntax for multi-line comments).

## `raw`

**Syntax:** `(raw "some Haskell statement")` or `(raw "some Haskell expression")`

**Transpiles into:** The Haskell statement or expression provided.

**Example:**

```
(raw "foo :: Foo") -- Transpiles into: foo :: Foo
(= foo () (raw "bar @Baz")) -- Transpiles into: foo = bar @Baz
```

**Description:**

Axel doesn't currently support all of Haskell's syntax natively (but we're working on it! https://github.com/axellang/axel/issues/2). So, if you run into a limitation of Axel's syntax, or just want to quickly use a Haskell snippet inside an Axel program, you can use Axel's provided escape-hatch: `raw`.

For example, if you want to use Template Haskell inside an Axel program – e.g. `makeLenses ''Foo` – just wrap the statement with a call to `raw` and everything will work as you expect – e.g. `(raw "makeLenses ''Foo")`. Or, let's say you want to use a type application, which doesn't yet have dedicated Axel syntax – e.g. `foo @Bar baz`. Use `raw`, like so: `(foo (raw "@Bar") baz)`.

This even means that you can gradually convert a Haskell file to Axel, by wrapping each statement in its own call to `raw` and then converting them as you find convenient!

## **TODO Finish**