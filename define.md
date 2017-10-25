## `%define` preprocessor directive

    %define search_token_list replacement_token_list
    %define `search_token_list` replacement_token_list

`search_token_list` is a list of tokens to search for. `replacement_token_list` is a list of tokens that will replace the source tokens matching `search_token_list`. If `search_token_list` needs to have spaces, enclose it in backticks `` ` ``.

---

Variables are preserved, so this directive:

    %define x**y pow(x,y)

Will replace this code:

    int power = foo ** bar;

With this code:

    int power = pow(foo,bar);

---

The replacement will occur when there is a list of tokens in the source that matches the types of `search_token_list`, so this directive:

    %define int&x int*x

Will replace this code:

    int f(char &c)

With this code:

    int f(char *c)