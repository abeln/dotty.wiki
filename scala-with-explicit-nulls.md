![project logo](https://i.imgur.com/587FGRs.png)

Scala with explicit nulls
=========================
This is a version of the [Dotty](http://dotty.epfl.ch/) compiler where Scala reference types are _non-nullable_ by default.

This means that `val x: String = null` no longer type-checks. Instead, you can use [union types](https://dotty.epfl.ch/docs/reference/union-types.html) to get nullability back: `val x: String|Null = null`.

Features
========
✅ = done | 🔶 = in progress | 🔴 = planned

### 🔶 Initial version
  - ✅ `Null` is not a subtype of reference types 
    ```
    val x: String = null // no longer compiles
    ```
  - ✅ Nullability is expressible via union types
    ```
    val x: String|Null = null // ok
    ```
  - 🔶 Scala "nullifies" types that come from Java (argument types and method argument _and_ return types)
    ```
    val x = "abc".substring(2) // x has type String|JavaNull    

    nullify(T)    -> T|JavaNull                      (if T is not generic)
    nullify(C[T]) -> C[nullify(T)|JavaNull]|JavaNull (if T is generic)
    ```
  - ✅ The `JavaNull` type is "transparent" w.r.t field selections:
    ```
    val x: Person = ??? // Person is defined in Java
    val y = x.getName() // inferred type is String|JavaNull
    y.length() // type-checks, because JavaNull is "transparent"
               // can also throw NPE
    ```
  - 🔶 Positive, negative, and run tests pass
  - 🔶 Basic flow-sensitive type inference
    ```
    val x: String|Null = ???
    if (x != null) {
      // x has type String here
    }
    ```
  - 🔶 Dotty bootstraps with explicit nulls
  - 🔶 PR to Dotty team

### 🔴 Feature complete
  - More sophisticated type inference
    ```
    val x: String|Null = ???
    if (x == null) {
      return false
    }
    // x has type String here
    ```
  - Java @NotNull annotation recognized 


