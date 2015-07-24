This page should demonstrate cases and how they are interpreted structurally. 

Given
```latex
\block[section \above par, heading \default par \bare heading]
```
the source text
```latex
\section[Title of this section]
A first paragraph

A second one that spans
multiple lines
```
is expanded to
```latex
\section
\heading Title of this section 
\par A first paragraph

\par A second one that spans
multiple lines
```
what would normalise to
```latex
\section{
 \heading{Title of this section}
 \par{A first paragraph}
 \par{A second one that spans multiple lines}
}
```

This suggest that a text (of an `text` element) ends at the start of the next element or the next blank line, but only if it did start on the same line as the text element. If a text element does not have any text an the same line the text on the next line belongs to another element that is determined from the `default` of the enclosing text element.