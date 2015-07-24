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