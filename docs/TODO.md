==TODO list for zerg==

===Known bugs and limitations===

* Finish `--version`

* Finish `--nargs REMAINDER`

* Rationalize separators allowed between option aliases, choices, and
in compact vs. full. Probably allow [,|\s]+

* You can't have an option with *refname* "results" if you're using
`--var-style` assoc for that parser. Not a showstopper since you can
use `--dest`.

* Finish `_zerg_def_to_case`

===Option syntax support===

* Probably should add support for +n -n options, as needed for
`head`, `tail`, `split`, editors. Oh, and -0 for null separaters like xargs.

* Finish support for short option bundling. This needs to be optional,
since -tvf could be three options, but some things (esp. X11 tools, gcc, ...)
want single-hyphen with long option names instead, like

* Allow dcls for positional args? In that case, rename their parser option
items in the parser assoc so they can't collide with plain names.

* 'switches' uses +x for short opts, so `is_argname` allows it. Ok?

* Implement `ignore-hyphens` parser option?

* Allow changing the negation prefix?

* Maybe add `prefix_chars` (e.g. for "+")?


===Doc-related===

* Finish metavar insertion into usage.

* Add `--metavar-short` or similar so
the names don't just repeat the arg name when `--metavar` is not set, but
abbreviate to first letter or something.

* Option to (not) add `choices` to usage output

* Avoid redundant usage info for negated options

* Trigger `usage` display on certain errors

* Option to exclude parent parser(s) from generated option list.
Or show as a single msg such as "Also supports the options of xxx."


===Features===

*** Add good messages or even VMS-like prompts, for required params.

*** Maybe a path option that tweaks it to the next-avaiable serial-numberd
version, again like VMS? Might as well rescue the couple features I liked...

* Finish 'switches' support in argparse and case exports.

* How should "switches" appear in help? Just as the positive, maybe with
an appended " (negatable)" or similar?

* Add capability to give any number of argname:typename=defaultval items
at once on zerg_new!!! See [zerg_compact.sh].
    parser_new MYPARSER -- \
    'quiet|q:store_true[Reduce messages]' \
    'format:choice(xml,json,yaml)[Output format]' \
    'out:path=foo.log[Where to write results]'

* Integrate `zerg_use` into compact -- maybe just @PAR__ref? Or is
it enough to just use `--parent`? Does `zerg-use` allow multiple?

* zsh autocomplete file generation.
probably just add a `zsh-completion` option to `zerg_add`, used only for this.

* Should `zerg_actions_re` accept [-_] just to be forgiving?

* Check parser compatibility with `zerg_parent`: add_help, case, ....

* Add `parser_new` option to set result dict name?

* Make zerg functions use zerg for options, mainly to get abbrevs?
Document `zerg_add` option abbrevs.


===`aa` library===

* Finish rest of extras/.

* Should aa provide a way to find all key(s) matching a given value?

* aa_from_string: There should probably be an option to treat the tokens
as alternating keys and values.

* Support `quoting` setting for `zsh_quote` and `aa_export`

* Should `aa_get` offer choice of q/qq/qqq/qqqq and 'quoting'?

* `aa-get` option to store vs. just parse?

* Lose unneeded calls to `aa_get` and `aa_set` (for small speedup)

* Add array-to-assoc conversion


===Types===

* Need a way to use options/subtypes to (some) types with `--type`. Perhaps:
like `zerg_add --type 'path -r -e'` so you just unbundle the tokens when
calling `is_path` (or whatever). Code to parse/store, but not use, is in.

* Add a clean way to specify `is_xxx` options with `zerg_add --type`.

* Potential types:
    * [glob]
    * [host] numeric vs. named?
    * [user] numeric vs named
    * [group] numeric vs named
    * date portions
    * pos/neg/nonpos int?

* Should `--format` do something? Integrate wth typeset?
Use with aa_get, aa-export, and for storing from zerg_parse?

* Add option to pick which form to accept for `is_lang`. Perhaps also
check specific codes (or add types for ISO language and country codes)

* Check specific codes for `is_lang`? Add type for country, script?
Could do as below (though Language only seems to know the 2-letter forms):
    perl -e 'use Locale::Country; print code2country("US");'
    perl -e 'use Locale::Language; print code2language("EN");'
    perl -e 'use Locale::Script; print code2script("latn");'

* Maybe add `is_path` tests like [ugo][rwx], tests for fifos, whiteouts, etc.

* Check whether Linux uses en_GB.ISO8859-1 or en_GB.ISO-8859-1.

* Should `is_float` make nan/inf optional?

* Finish type `packed`???
    * perhaps interconvert w/ varname (shoulds varname self-label? =*name?
    * anything special for object definitions?
