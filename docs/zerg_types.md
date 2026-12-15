==Help on types in zerg==

This is help for the values of the `--type` argument of `zerg_add`, and
the assiated `is_xxx` test functions.
These types govern the strings users can specify on the command line
for options of any particular type.
Other types may be added. See [TODO.md].

All this is set up via [zerg_types.sh] (which is one of the things called
by the more general [zerg_setup.sh]).

zerg's types serve about the same purpose as values for the `type` argument of
Python's `argparse.add_argument`. In both cases they mean that a given string
*can be interpreted as* the given type, and saying an argument is type `int`
means the command line item must be a string that amounts to a decimal integer,
such as "64".

However, Python argparse *also* converts the string to its internal type.
zerg does not, because zsh types are fewer, and work differently,
from Python types. In zsh (( "64" == 64 )), but in Python ( "63" != 64 ).

In zerg, the string is checked but still returned unchanged (unless
`--fold` was specified, or it was an abbreviated `choices` value, etc.).
So if you declare a zerg argument to be of type `hexint`, then `0xF00D'
is returned as "0xF00D", not as "61453".

Zerg provides the usual "int" for decimal integer arguments, but also types
such as `hexint` for a base-16 expression such as "0xA0".
This is common enough, I think, to deserve off-the-shelf support
("batteries included", y'know).
There are also `octint`, `binint`, and `anyint` (which allows any of those).

There are also convenience types for dates, times,
urls, process ids, and some mathematical types such as `prob`, `logprob`,
and `complex`. Tensors have rudimentary support, represented as space
separated sequences of floats, "(", and ")", with optional shape checking
(this should be readable by many

The types are listed in a zsh associative array named `zerg_types`, which is
created by [zerg_setup.sh]. Each has its name (all lower case) as the key,
and the value is a near-equivalent Python type. The Python type is used
mainly by `zerg_to_argparser()`. `zergtypename` is itself a zerg type.

*Note*: zerg also provides [lib/utils/zerg_types.py], which
defines a function for each zerg type that can be passed to Python's
argparse.add_argument's `type` parameter. These functions recognize the
appropriate strings, test semantics if applicable, cast if needed (as
normal for Python argparse), and return the result. For example,
after importing `zerg_types` you can use zerg types like this:

```
    myparser.add_argument("--value", type=hexint, help=...)
```

The zerg 'path' type accepts a variety of options, such as to distinguish
files from directories, writable files, etc. These can generally be used
like this, setting flag options to True as needed:

```
    myparser.add_argument("--value", type=partial(path, w=True, new=True)...)
```


==Other functions==

Each type has a tester named `is_` plus the (lower case) type name, such as
`is_int`. These succeed (return code 0) if the string passed fits the type. If
the string does not match the type, return code 1 is returned and a
message is printed (unless the function was given `-q` or `--quiet`).
A few of the `is_` functions offer options, such as `is_pid` checking whether
a process not only exists but is signalable, or `is_path` checking existence.

Other functions provided by `zerg_types.sh`:

* `is_of_type [name] [string]` -- this is just another way to run the `is_`
  function for a given zerg type name.

* `zerg_ord [char]` returns the numeric code point for the character

* `zerg_chr [int]` returns the literal Unicode character corresponding
  to a code point


==The types==


===Integer types===

* `int` -- a decimal integer, optionally signed.

* `hexint` -- a hexadecimal integer like 0xFE01.

* `octint` -- an octal integer like 0o777.

* `binint` -- a binary integer like 0b10111110.

* `anyint` -- an int in any of those forms.

* `unsigned` -- a decimal integer with no sign prefix.

* `pid` -- an active process ID. The `is_pid` test can also take
  a `-a` (or `--active`) option, to accept only active (signalable) processes.

The letters indicating base (b, o, and x) are recognized regardless of case.


===Boolean type===

* `bool` -- This type is not commonly used, because True/False options are
often implemented via `--action "store_true"` and/or `--action "store_false"`
(or `action=switches` which in zerg creates both in one step).
If you do specify `--type bool`, a few conventional values are
recognized. zsh's conventional ""
counts as false (as it does if you specify `type=bool` for Python argparse).
For Python argparse, it seems that anything else counts as True (even 0,
presumably because argparse sees string "0", not int 0).
In zsh likewise, any non-empty strings counts as true. That, of course, would
mean `is_bool` could never return false. Instead, zerg `is_bool` accepts
only "1" (though leading zeroes are allowed) and "".
If `--loose` is set, it accepts a slightly large set:
   For True: 1 true yes on y
   For False: 0 false no off n ""

===Floating-point types===

* `float` -- A floating-point decimal value, allowing exponential notation.
  IEEE special values 'NaN', 'Inf', and '-Inf' are accepted (they are
  case insensitive), though perhaps this should be optional.

* `prob` -- A `float` in the range from 0.0 to 1.0 (inclusive), as for a   probability.

* `logprob` -- A non-positive `float`, as for the logarithm of a probability.

* `complex` -- A complex number in a form such as -3.14+1.618i.
  The trailing `i` can be any of [iIjJ]. A float with no imaginary part is
  also accepted.

* `tensor` -- A string consisting of one or more floats,
  separated by spaces, delimiters and/or grouping characters.
  Spaces are not required around grouping and separator characters.
  If groups are present they must balance.

zerg does not do much with tensors other than provide `is_tensor`, but it
provides a few options to accommodate the formats used in several common
numerical packages (these options are still experimental):

  * --group can be set to "()", "[]", "{}", "".
  * --sep can be set to ",", ";", "" (none except of course spaces).
    Really any non-alphanumeric character can be used ("." would be
    unwise unless all your numbers are integers).
  * --shape can be set to a list of integers and/or "*"s. If it is, then
   `is_tensor` will check the actual size at each dimension

For example, without `--shape` these all pass,
but with `---shape "4 4"` the first one fails:

    "( (1 2 3 4) (5) (6 7) )"
    "( ( 1E-10 2 3 4) ( 5 6 7 -8 ) (9 10 11 12) (13 14 15 +16.0) )"
    "( ( 0.110001 0.1234567891011 0.235711131719 0.412454033 )
      ( 0.57721 0.6180338 0.91596 1.839 )
      ( 1.3247 1.20205 1.6180338 2.502 )
      ( 2.685 2.71828 3.14159 4.669 6.28318) )"

The outer grouping delimiters may not be omitted when using --shape. For
example, "((1 2) (3 4)) " satisfies `--shape "2 2"`, but "(1 2) (3 4)" does not.

If specified, `--shape` must have a value consisting of one or more space
separated items, each of which must be a positive integer, or "*" to indicate any
size is acceptable for that dimension.

There is presently no provision for non-float tensor items (except the
usual Nan, Inf, and -Inf), or for bases other than 10.


===String types===

"string" very often is used as a catch-all for other types, leaving
constraints aside. In zsh most variables are technically strings even when
more accurate types are available -- it's slightly easier to type `local n=1`
even when `local -i n=1` would be slightly safer and more precise.
There are many cases like variable names, dates, language codes, and
countless "enums" that are highly constrained, not merely generic "strings".
zerg provides several subtypes of string, and the zerg argument parser
can use them as argument types.

* `str` -- any string.

* `char` -- a single character (or more technically, a single
  Unicode code point). Unicode characters beyond ASCII take more than
  one byte to store, but still constitute one code point.
  Combining characters such as separate diacritics do count as separate
  code points unless you specify `is_char --combining`.
  The test in that case is accomplished via `wc -m`.

* `ident` -- an identifier (not necessarily already in use; see `varname`).
  Identifiers must start with an ASCII letter or underscore,
  and may continue with more ASCII letters, digits, and/or underscores.

  Note: Integers are not considered identifiers by zerg `is_ident` and its kin.
  zsh allows assignment to, and expansion of, such variables (like `999=foo`).
  But `typeset`, `env`, etc. seem unaware of them, while `-v` says
  they exist whether they do or not.

* `idents` -- one or more `ident` items, separated by whitespace.

* `uident` -- a Unicode identifier. The intent is to resemble
  identifiers as in programming and related languages that support Unicode names,
  but the rules are fairly loose.

* `uidents` -- one or more `uident` items, separated by whitespace.

* `argname` -- a typical command-line argument (option) name.
  Either a hyphen plus one letter; or two hyphens, a letter,
  and perhaps continuing with more letters, digits, and/or underscores.
  It also accepts `+` plus one letter.
  It does not currently accept bundled single-character options (neither
  does `zerg_parse` at this time). Note: Like other `is_xxx` functions,
  `is_argname` does accept a `-q` option to avoid a message on failure.
  But one might very well want to test the string "-q". Because of this,
  using "--" before the argument to be tested is good practice.

  Both in Python argparse and in zerg, argument names are converted for
  use as destination variable names by dropping the leading hyphen(s)
  and changing internal hyphens to underscores. `zerg_opt_to_var` does this.
  Similarly, argument definitions are stored in assocs named by
  the parser that created them, 2 underscores, and the argument's reference name
  as transformed via `zerg_opt_to_var`. See also `zerg_var_to_opt`,
  `zerg_new`, and `zerg_add` for more details.

* `builtin` -- a command built into zsh, such as `cd`. This does not include
  zsh reserved words (for which see `reserved`).

* `cmdname` -- the name of a currently-available command. This includes
  executables along PATH, aliases, builtins, and shell functions.
  This does not presently return 0 (success) for shell reserved words.
  However, those case be tested with `is_reserved`.

* `reserved` -- the name of a shell reserved word. These are available
  in zsh's built-in array `$reswords`.

* `varname` -- the name of a currently-available shell variable.
  If a second argument is given it should be the name of a zsh variable type,
  and the variable will be tested for whether it's of that type
  (namely undef, scalar, integer, float, array, or assoc -- see `zsh_type`).
  To test for a legal zsh variable name but not necessarily
  one that exists, see `ident`.

* `zergtypename` -- the name of a zerg-defined datatype. See `$zerg_types`
  and [zerg_types.md].

* `regex` -- an actual regex expression. Not to be confused with
  a string *that matches* a particular expression.

* `path` -- a file, directory, or similar path in the
  file system. Checking rejects ['"`( ){}\[\]+=:;?<>,|\\!@%^&*] unless you
  set `--loose`. There are not named sub-types to distinguish paths that would
  match zsh file-tests such as `-d -e -f -r -w -x -N`. However, the `is_path`
  function does have these and a few other tests as options.

* `url` -- loose checking.

* `lang` -- a language code. Currently this accepts either the form defined
  by ISO 639 and several RFCs (used in HTML, XML, and other places),
  such as "en-us" or the form seen in locale's `LANG`, such as "en_US.UTF-8".
  Specific country, language, and writing-system names are not checked.

* `encoding` -- a character encoding scheme. This is checked via `iconv -l`,
  which has a wide selection of names. All the names there consist of
  uppercase ASCII letters, ASCII digits, hyphen, underscore, and occasional
  [:.()+].

* `locale` -- a name of a locale, installed as a sub-directory of
  [/usr/share/locale/] as typical for *nix systems. If [/usr/share/locale/]
  is not found, anything is accepted (for now).

* `format` -- a single %-initial format code as understood by zsh `printf`.
  There are a lot to these, and they're not quite the same as in C or Python.


===Enumerations===

There is no enum type in zerg. Enumerations are just handled as lists
of strings (more specifically, `ident`s).
Particular argument definitions use `--choices` to constrain the value
to any of several `ident` values. There are `parser_new` options to ignore case
and/or to recognize abbreviations for choices. Enums can also
be simulated using regexes and the `--pattern` option of `zerg_add`.


===Date and time types===

* `time` -- a time in ISO 8601 form: hh:mm:ss.
  Leading zeroes are not required.
  Fractional seconds can be appended as .nnn.
  A time zone offset can be added as "Z" (for UTC) or as a plus or minus
  sign followed by hh:mm.

  ```
    12:01:59
    12:01:59Z
    23:59:59-05:00
    00:00:00.001Z
  ```

* `date` -- a date in ISO 8601 form: yyyy-mm-dd.
  The usual truncations are supported, such as "2025-09".
  There is no support for locale-specific form(s).

* `datetime` -- a date and time in ISO 8601 form (joined by a "T"), such as
  `2025-10-19T00:00:00.000-5:00`.

* `duration` -- an amount of time. For the moment, this is merely a number
  followed by one of s, m, h, or d for units. I expect to fix this to
  support full ISO 8601 duration values, which start with `P` and then
  continue with one or more number+unit parts, in descending order of size
  (and with "T" to separate date-sized vs. time-sized parts):

    P[n]Y[n]M[n]DT[n]H[n]M[n]S

* `epoch` -- this is for a *nix "Epoch time", the number of seconds since
  the start of 1970. Syntactically this is just a `float`, so can represent
  sub-second precision and dates prior to 1970 (although other issues arise
  ranging from leap-seconds to the Gregorian calendar reform).


==Packed type==

The `packed` type can be used to store a full definition of a zsh variable
as a string. That string can be stored in a file, in an item of a zsh
array or associative array, as the value of a zsh scalar variable, etc.
This is not the same as storing a reference to a variable in another variable.
For that, see zsh's `${(P)x}` construct and the zerg `varname` type.

The form stored is the same as the output `typeset -p` produces.
Given such a string, the variable can be reconstituted by `eval` on the
string. The value portion can be separated by splitting at the first "=",
or using zerg's `_extract_rhs` function.

As with any use of `eval`, evaluating packed values carries a risk of
injection attacks. To slightly decrease the risk, any appearance of
semicolon disqualifies a value from passing `is_packed`. But this is
only a slight help. If you eval such values, be careful.
