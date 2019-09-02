eBL-ATF is based on [Oracc-ATF](http://oracc.museum.upenn.edu/doc/help/editinginatf/index.html) but is not fully compatible with other ATF flavours. eBL-ATF uses UTF-8 encoding.

## Lines

| Line Type    | Definition |
| -------------|------------|
| Empty line   | A line without any characters |
| Control line | Any line starting with `=:`, `$`, `@`, `&`, or `#`. |
| Text line    | A line starting with a line number (non-spaces followed by a dot) and space followed by text. |

See: [ATF Structure Tutorial](http://oracc.museum.upenn.edu/doc/help/editinginatf/primer/structuretutorial/index.html)

## Text

Text is a series of tokens separated by spaces.

See: [ATF Inline Tutorial](http://oracc.museum.upenn.edu/doc/help/editinginatf/primer/inlinetutorial/index.html) and [ATF Quick Reference](http://oracc.museum.upenn.edu/doc/help/editinginatf/quickreference/index.html)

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