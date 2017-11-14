## `#replace` preprocessor directive

    #replace source_token replacement_value

`#replace` finds any token in the source exactly matching `source_token` (value, type, etc) and replaces the value with `replacement_value`.

Note that nothing except value is changed - no matter what `replacement_value` is, the value of `source_token` will be replaced. So this directive:

    #replace foo x*y*z

Replaces this code:

    int foo = 3;

with this code:

    int x*y*z = 3;

`#replace` is similar to `#define` (without the `#define f(x)` capability), except it can replace anything, such as commas or semicolons.