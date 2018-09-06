Scala with explicit nulls
=========================
This is a version of the [Dotty](http://dotty.epfl.ch/) compiler where Scala reference types are _non-nullable_ by default.

This means that `val x: String = null` no longer type-checks. Instead, you can use [union types](https://dotty.epfl.ch/docs/reference/union-types.html) to get nullability back: `val x: String|Null = null`.

Features
========
:white_check_mark: 



