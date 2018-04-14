Arrays in Open Day Dialogue are simple to use, and can be very powerful in some cases.

The sizes of arrays are dynamic- you can expand them whenever you please. Internally, when arrays are created, such as `$ex = [1, 2, 3]`, the interpreter will typically (and should) initialize the array with a size of 3 (or another length). Technically, the interpreter knows what the size will be by the `MakeArray` instruction's operand 1, which is the length.

The types of values in arrays are dynamic, just as a variable can have any type (that can even change). So, that means `$ex = ["Hello!", 1, 3.1415926535]` is valid.