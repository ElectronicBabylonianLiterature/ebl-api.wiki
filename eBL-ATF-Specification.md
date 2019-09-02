eBL-ATF is based on [Oracc-ATF](http://oracc.museum.upenn.edu/doc/help/editinginatf/index.html) but is not fully compatible with other ATF flavours. eBL-ATF uses UTF-8 encoding.

## Lines

| Line Type    | Definition |
| -------------|------------|
| Empty line   | A line without any characters |
| Control line | Any line starting with `=:`, `$`, `@`, `&`, or `#`. |
| Text line    | A line starting with a line number (non-spaces followed by a dot) and space followed by text. |

```ebnf
ebl-atf = line, { '\n', line };

line = empty-line | control-line | text-line;

empty-line = '';

control-line = '=:' | '$' | '@' | '&' | '#', { ? any UTF-8 character ? };

text-line = line-number, ' ', ? text ? ;
line-number = not-space, { not-space }, '.';
not-space = ? any UTF-8 character ? - ' ';
```

See: [ATF Structure Tutorial](http://oracc.museum.upenn.edu/doc/help/editinginatf/primer/structuretutorial/index.html)

## Text

Text is a series of tokens separated by a word separator (space). The separator can sometimes be omitted.

| Token Type   | Definition | Lemmatizable | Alignable | Notes |
| -------------|------------|--------------|-----------|-------|
| Tabulation   | `($___$)` | No | No | |
| Column       | `&` or `&` followed by numbers | No | No | |
| Divider      | `\|`, `:'`, `:"`, `:.`, `::`, `:?`, `:`, `;`, or `/` | No | No | Must be followed by the separator or end of the line. Can be followed by flags and modifiers and surrounded with broken away. |
| Commentary Protocol | `!qt`, `!bs`, `!cm`, or `!zz` | No | No | |
| Document Oriented Gloss | `{(` or `)}` | No | No | |
| Shift | `%` followed by one or more word characters | No | No | See Shifts below for a list of supported codes. |
| Erasure | `°` + erased words + `\` +  words written over erasure+ `°` | Special | Special | Must be followed by a separator or end of line. Erasure markers and erased words are not lemmatizable or alignable, but words written over erasure can be. |
| Word | Readings or graphemes separated by joiner. | Maybe | Maybe | See Word below for full definition. |
| Lone Determinative | A word consisting only a determinative part. | No | No | |
| Omission or Removal | `<<`, `<(`, `<`, `>>`, `)>`, or `>` | No | No | |
| Broken Away | `[` or `]`| No | No | |
| Perhaps Broken Away | `(` or `)` | No | No | |
| Unknown Number of Signs | `...` | No | No | |
| Line Continuation | `→` | No | No | Must be at the end of the line. Will be replaced by a $-line in the future.

See: [ATF Inline Tutorial](http://oracc.museum.upenn.edu/doc/help/editinginatf/primer/inlinetutorial/index.html) and [ATF Quick Reference](http://oracc.museum.upenn.edu/doc/help/editinginatf/quickreference/index.html)

### Shifts

Shifts change the language and normalization of the subsequent words until the end of the line.

| Shift        | Language | Normalized |
| -------------|----------|------------|
| `%n` | Akkadian | Yes |
| `%ma` | Akkadian | No |
| `%mb` | Akkadian | No |
| `%na` | Akkadian | No |
| `%nb` | Akkadian | No |
| `%lb` | Akkadian | No |
| `%sb` | Akkadian | No |
| `%a` | Akkadian | No |
| `%akk` | Akkadian | No |
| `%eakk` | Akkadian | No |
| `%oakk` | Akkadian | No |
| `%ur3akk` | Akkadian | No |
| `%oa` | Akkadian | No |
| `%ob` | Akkadian | No |
| `%sux` | Sumerian | No |
| `%es` | Emesal | No |
| `%e` | Emesal | No |
| `%n` | Akkadian | No |

Any other shifts are considered valid and have language *Unknown*. Akkadian and Unknown are lemmatizable.

### Word

A word can be lemmatizable or alignable depending on the context. A word is considered partial if starts or end ends with `-`, `.`, or `+`. A *lone determinative* is a special case of a partial word.

Word and lone determinative grammar in [EBNF](https://en.wikipedia.org/wiki/Extended_Backus–Naur_form):

```ebnf
lone-determinative = [ omission ],
                     determinative-open,
                     [ broken-away-open ],
                     variant, { { joiner }, variant }
                     [ broken-away-close ],
                     determinatice-close,
                     [ omission ];

word = [ joiner, { joiner }, open-broken-away ],
       [ open-omission ],
       ( erasure, { part-joiner, erasure | parts } | parts )
       [ close-omission ],
       [ close-broken_away, joiner, { joiner } ];

erasure = '°', [ parts ], '\', [ parts ], '°';

parts = ( variant,  { part-joiner, determinative | variant } ) |
        ( determinative, part-joiner, determinative | variant, { part-joiner, determinative | variant} );

determinative = [ omission ],
                determinative-open,
                [ broken-away-open ],
                variant,  { part-joiner, variant },
                [ broken-away-close ],
                determinatice-close,
                [ omission ];
determinative-open = '{+' | '{';
determinatice-close = '}';

part-joiner = [ open-broken-away ],
              [ open-omission ],
              { joiner },
              [ close-omission ],
              [ close-broken_away ];

joiner = linguistic-gloss | '-' | '+' | '.';
linguistic-gloss = '{{' | '}}';

variant = variant-part, { variant-separator , variant-part };
variant-part = unknown | value-with-sign | value | compound-grapheme | grapheme | divider;

value-with-sign = value, [ '!' ], '(', compound-grapheme, ')';

value = value-character, { [ broken-away ], value-character }, [ sub-index ], modifier, flag;
value-character = 'a' | 'ā' | 'â' | 'b' | 'd' | 'e' | 'ē' | 'ê' | 'g' | 'h' | 'i' | 'ī' | 'î' | 'y' | 'k' | 'l' | 'm' | 'n' | 'p' | 'q' | 'r' | 's' | 'ṣ' | 'š' | 't' | 'ṭ' | 'u' | 'ū' | 'û' | 'w' | 'z' | 'ḫ' | decimal-digit;
sub-index = sub-index-character, { sub-index-character };

compound-grapheme = [ '|' ],
                    compound-part, { { compound-operator }, compound-part },
                    [ '|' ];
compound-part = grapheme, { variant-separator, grapheme };
compound-operator = '.' | '×' | '%' | '&' | '+' | '(' | ')';

grapheme = [ '$' ], grapheme-character, 
           { [ broken-away ], grapheme-character },
           modifier,
           flag;
grapheme-character = ? A-Za-z ? 
                   | 'Ṣ' | 'Š' | 'Ṭ' 
                   | 'ṣ' | 'š' | 'ṭ'
                   | decimal-digit
                   | sub-index-character - 'ₓ';

divider = [ broken-away ],
          '|' | ":'" | ':"' | ':.' | '::' | ':?' | ':' | ';' | '/',
          modifier,
          flag,
          [ broken-away ];

unknown = 'X' | 'x', flag;

variant-separator = '/';

flag = { '!' | '?' | '*' | '#' };
modifier = { '@', 'c' | 'f' | 'g' | 's' | 't' | 'n' | 'z'  | 'k' | 'r' | 'h' | 'v' | ( decimal-digit, { decimal-digit } ) };

omission = open-omission | close-omission;
open-omission = '<<' | '<(' | '<';
close-omission = '>>' | ')>' | '>';

broken-away = open-broken-away | close-broken-away;
open-broken-away = '[(' | ? Not { ?, '(' | '[';
close-broken-away = ')]' | ')', ? Not } ? | ')';

sub-index-character = '₀' | '₁' | '₂' | '₃' | '₄' | '₅' | '₆' | '₇' | '₈' | '₉' | 'ₓ';
decimal-digit = '0' | '1' | '2' | '3' | '4' | '5' | '6' | '7' | '8' | '9'
```

## Validation

The ATF should be parseable using the specification above. In addition, it must pass [pyoracc](https://github.com/oracc/pyoracc)validation and not contain unknown readings. To make the ATF valid according to pyoracc a fake header is added to the input:

```
&XXX = XXX
#project: eblo
#atf: lang akk-x-stdbab
#atf: use unicode
#atf: use math
#atf: use legacy
```

The only purpose of the header is to make the pyoracc accept the ATF and it is not saved to the database. To check the readings the ATF is stripped from all other characters except readings and graphemes. Each reading must match a value in the sign list.

Sometimes when the validation or parsing logic is updated existing transliterations can become invalid. It should still be possible to load these transliterations but saving them results in an error until the syntax has been corrected.