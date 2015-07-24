Based on information from [quickcite](http://www.cite.auckland.ac.nz/index.php?p=quickcite) this is the APA 6 style:

    Author. (Year of publication). Title of book. Place of publication: Publisher.

For example

    Smith, A. R. (2056). Teaching and learning in higher education. Auckland, New Zealand: University Books.

We could capture that as

```latex
\meta[author]
\meta[year]
\meta[title]
\meta[place]
\meta[publisher]
\meta[key \kind ref]
\block[citation \expect key, author, year, title, place, publisher \bare key]
```

and use it like
```latex
\citation[   SAR2056
  \author    Smith, A. R.
  \year      2056
  \title     Teaching and learning in higher education
  \place     Auckland, New Zealand
  \publisher University
```
First question: how to reference that? The key surely plays a role and an inline element needs to be defined that could be used like `\cite[SAR2056]`.


The interesting part is yet to be defined: how does one specify how to output such a block in different styles/formats of reference. Or is this non-contentual in the sense that the rendering system gets to decide if and how to present the information given by the meta-data. The fact that meta data is used to describe the citation and not a composition of text elements does suggest this.