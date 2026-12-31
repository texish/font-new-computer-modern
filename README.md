# New Computer Modern

New Computer Modern is a form of Computer Modern with many more characters, by Antonis Tsolomitis. New Computer Modern Math is its font for mathematics.

| Typeface | Short name | Scripts | Styles |
|---|---|---|---|
| New Computer Modern | `newcm` | Latin, Greek, Cyrillic, and Hebrew | Regular, italic, bold, and bold italic |
| New Computer Modern Math | `newcmmath` | the symbols of mathematics | Regular |

Add both to a project:

    texish add newcm

and name the first in the document:

    \setmainfont{New Computer Modern}

Formulas beside it are then in New Computer Modern Math. Beside another typeface that is chosen by `\setmathfont{New Computer Modern Math}`.

The regular file is of version 7.1.1, and the other three of New Computer Modern of version 8.1.1.

The package needs texish 0.0.7. Up to version 1.1.0 New Computer Modern Math was the package `newcmmath`; a document that names that takes it out of `packages`.

The license is the GUST Font License. Its text is in `LICENSE` and beside the fonts.
