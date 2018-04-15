**This document applies to version 4 of the interpreter and file format.**

## Types
|Name|ID|C# Representation|Extra Information|
|---|---|---|---|
|Double|0|double|64-bit floating point number|
|Int32|1|int|signed 32-bit integer|
|String|2|string|zero-terminated in binary files, UTF-8|
|Boolean|3|bool|one-byte in binary files, any non-zero value is true|
|Undefined|4|N/A|a value with no value, can only be converted to string|
|Variable|5|N/A|a string reference to a variable (its name)|
|RawIdentifier|6|N/A|raw text (only used in command arguments)|
|Array|7|N/A|an array of values|

## Conversions
Any conversions not listed here simply *do not exist*, so attempting them will fail.

* Double
  * -> Int32
     * Rounds~~Truncates~~ double to Int32. *(as of format 4, it will round instead of truncating)*
  * -> String
     * Converts value to text form via the engine's/language's standard conversion. While there is no direct standard, it's recommended that this be something like C#'s Double `ToString` method.
  * -> Boolean
     * Any non-zero value is true.
* Int32
  * -> Double
     * Simply casts the int as a double.
  * -> String
     * Converts value to text form via the engine's/language's standard conversion. While there is no direct standard, it's recommended that this be something like C#'s Int32 `ToString` method.
  * -> Boolean
     * Any non-zero value is true.
* String
  * -> Double
     * Parses the pre-string as a double, using the engine's/language's standard conversion. While there is no direct standard, it's recommended that this be something like C#'s `double.Parse` method.
  * -> Int32
     * Parses the pre-string as a 32-bit integer, using the engine's/language's standard conversion. While there is no direct standard, it's recommended that this be something like C#'s `int.Parse` method.
  * -> Boolean
     * Any non-empty string is true.
* Boolean
  * -> Double
     * 1 if true, 0 if false
  * -> Int32
     * 1 if true, 0 if false
  * -> String
     * "true" if true, "false" if false
* ~~Variable~~ (As of format 4, this should never be necessary. It will be unsupported.)
  * -> ~~*any type*~~
     * ~~Resolves by its name to another type, which can further be converted if necessary.~~
* Undefined
  * -> String
     * "undefined"