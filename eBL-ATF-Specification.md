eBL-ATF is based on [Oracc-ATF](http://oracc.museum.upenn.edu/doc/help/editinginatf/index.html) but is not fully compatible with other ATF flavours. eBL-ATF uses UTF-8 encoding.

## Lines

| Line Type    | Definition |
| -------------|------------|
| Empty line   | A line without any characters |
| Control line | Any line starting with `=:`, `$`, `@`, `&`, or `#`. |
| Text line    | A line starting with a line number (non-spaces followed by a dot) and space followed by text. |

See: [ATF Structure Tutorial](http://oracc.museum.upenn.edu/doc/help/editinginatf/primer/structuretutorial/index.html)

## Text

Text is a series of tokens separated by a word separator (space). The separator can sometimes be omitted.

| Token Type   | Definition | Lemmatizable | Alignable | Notes |
| -------------|------------|--------------|-----------|-------|
| Tabulation   | `($___$)` | No | No | |
| Column       | `&` or `&` followed by numbers | No | No | |
| Divider      | `\|`, `:'`, `:"`, `:.`, `::`, `:?`, `:`, `;`, or `/` | No | No | Must be followed by the separator or end of the line. |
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