This example describes how a book could be split up in several documents.

This version uses 
- `~` is the self reference (or more correct the innermost parent - that is context - value for the same key).
- a value ends at the next recognized _key_ of form `[a-z ]+:`
- `"` quotes for values that should have leading or tailing white-space or include text that would otherwise be misinterpreted as pairs. To quote in quotes multi-quotes as `""` or `"""` are used.

```
book: [
  title: Nineteen Eighty-Four
  author: George Orwell
  language: English
  genre: [ negative utopian, dystopian, fiction ]
  tone: dark
  tone: frustrated
  tone: pessimistic
  source: http://www.sparknotes.com/lit/1984/facts.html

  part: [book: ~ no: > ]
]
```

- The `book` is attributed with a `author` and `original language` reference.
- The content of the book is similar to its title `Nineteen Eighty-Four`
- A order list of content is included where _it_ is the `part` pair and that has a `book` pair with same value as this `+book` and a `no` pair used to sort the included documents by ascending value.

```
part: [
  book: Nineteen Eighty-Four
  title: Part One
  no: 1

  chapter: [book: ~ part: ~ ]
]
```
- A order list of content is included where _it_ is the `chapter` pair and that has a `book` pair with same value as this `+book` and a `no` pair used to sort the included documents by ascending value.

Alternatively the parts might be described _embedded_ within the book.

```
book: [
  title: Nineteen Eighty-Four
  author: George Orwell
  original language: English

  part: [
    title: Part One
    chapter: [book: ~ part: ~]
  ]
  part: [
    title: Part Two
    chapter: [book: ~ part: ~]
  ]
  ...
]
```
- `part`s are declared as embedded declarations. They do not define a `no` pair. This is auto-incremented by `part`s occurring in the parent declaration. That `no` is a special auto-incrementing pair is done by deriving it from a `inc` _master_ pair.
- the `chapter`s of a part are those with same `book` and `part`. How `book` and `part` are identified is also derived from the pairs. A pair can extend `unique` to indicate that it is known to be a unique (globally unambiguous) value. If such pair does not exits a `name` extending pair is use such as `title` is. These must not be unique but are expected to in context. What context here just means that e.g. a `chapter` refers to the title by the attribute `book` and `title` is the name of a `book` (not a `car` or such). So if two books have that title we get a clash.

```
chapter: [
  book: Nineteen Eighty-Four
  part.no: 1 
  title: Chapter 1
  no: 1
  paragraph: 

It was a bright cold day in April, and the clocks were striking thirteen. Winston Smith, his chin nuzzled into his breast in an effort to escape the vile wind, slipped quickly through the glass doors of Victory Mansions, though not quickly enough to prevent a swirl of gritty dust from entering along with him.
  
  paragraph:

The hallway smelt of boiled cabbage and old rag mats. At one end of it a coloured poster, too large for indoor display, had been tacked to the wall. It depicted simply an enormous face, more than a metre wide: the face of a man of about forty-five, with a heavy black moustache and ruggedly handsome features. Winston made for the stairs. It was no use trying the lift. Even at the best of times it was seldom working, and at present the electric current was cut off during daylight hours. It was part of the economy drive in preparation for Hate Week. The flat was seven flights up, and Winston, who was thirty-nine and had a varicose ulcer above his right ankle, went slowly, resting several times on the way. On each landing, opposite the lift-shaft, the poster with the enormous face gazed from the wall. It was one of those pictures which are so contrived that the eyes follow you about when you move. BIG BROTHER IS WATCHING YOU, the caption beneath it ran.
  ...
]
```

How are the pairs for books defined itself?

```
doc: [
  a: book
  has: title
  has: author
  has: ISBN
  consists: [ part | chapter ]
]

doc: [
  a: chapter
  has: title
  consists: [ section | paragraph ]
  default: paragraph
]

doc: [ it: a resembles: it ]
doc: [ a: has resembles: about cardinality: 1 ]
doc: [ a: name resembles: about cardinality: 1 consists: text ]
doc: [ a: title resembles: name ]
doc: [ a: text resembles: value consists: character ]
doc: [ a: character resembles: value consists: {letter digit mark} ]
doc: [ a: inc resembles: about consists: number semantics: increment ]
doc: [ a: no resembles: inc ]
doc: [ a: letter resembles: value consists: /a-zA-Z/ ]
doc: [ a: number resembles: value consists: digit ]
doc: [ a: digit resembles: value consists: /0-9/ ]
doc: [ a: mark resembles: value consists: /.:;,!?()#'~\"§&%+-/ ]

doc: [ 
  it: doc 
  rel: resembles
  rel: consists
  about: semantics
  about: cardinality
]
```

- there are four basic types: `it`, `about`, `rel` and `value`
- there are two basic relations: `resembles` (_based on_) and `consists` (_has parts_)
- _value_ means it is just one thing and decomposing it into something else is going down a layer of abstraction

The `author` tag is interesting as it requires to state that it is _about it_ but also that an `author` _is a_ person, is similar to a writer and so forth. 

another idea would be to derive by defining a instance of `it`, `about` and so forth like we do with the `book`.

```
it: [
  key: book
  
]

about: [
  key: author
  rel: [ book, writing ]
]
```