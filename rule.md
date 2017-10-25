## `%rule` preprocessor directive

    %rule rule_name rule_mod

`%rule` modifies ECPP's `rule_name` with `rule_mod`, usually by adding it to a list.

|`rule_name`|`rule_mod`|
|-|-|
|`reserved`|adds `rule_mod` to the list of reserved tokens (e.g. `int`, `char`, etc)|
|`control_flow`|adds `rule_mod` to the list of control flow tokens (e.g. `if`, `for`, `while`, etc)|

Note that `%rule` directives are parsed individually at ECPP's startup (as they need to be parsed before tokenization). So no matter where `%rule` directives are in the source, they will all be parsed before anything else.