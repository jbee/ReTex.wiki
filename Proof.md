## Queries
A good proof of concept to see if queries are powerful enough is to test if they allow to 
specify a _table of contents_ in terms of a query. 

```latex
\toc?[\book ~ \chapter ?](
  chapter   => [chapter, section]
  section   => [section, paragraph]
  paragraph => [paragraph]
) 
```

this must support recursive filtering as we also want sections in chapters
and so forth. Idea in the example is that the matching document is filtered
by the keys. If a key occurs just the pairs with keys on the right are kept
if they again match a mapping they are mapped and so forth. 

It would be better to have a declarative way that describes the goal not the way
to get there.

```latex
\toc?[\book ~ \chapter ?](
  [no, chapter, 
    [no, section,
      no, paragraph]]
)
```