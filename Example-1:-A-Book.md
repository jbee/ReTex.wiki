This example describes how a book could be split up in several documents.

This version uses `+` to mark the _it_ pair and `-` to mark other pairs (in contrast to plain text).
`~` is the self reference (or outer pair reference).
A value ends at the next recognized _key_ of form `[-+][a-z ]+:`

```
[
  +book: Nineteen Eighty-Four
  -author: George Orwell
  -original language: English

  -chapter: [-book: ~ -no: > ]
]
```

- The `book` is attributed with a `author` and `original language` reference.
- The content of the book is similar to its title `Nineteen Eighty-Four`
- Furthermore a order list of content is included where _it_ is the `chapter` pair and that has a `book` pair with same value as this `+book` and a `no` pair used to sort the included documents by ascending value.