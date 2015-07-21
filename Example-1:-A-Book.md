This example describes how a book could be split up in several documents.

```latex
\book[
  \title    Nineteen Eighty-Four
  \author   George Orwell
  \language English
  \genre    negative utopian, dystopian, fiction 
  \tone     dark, frustrated, pessimistic
  \source   "http://www.sparknotes.com/lit/1984/facts.html"
]
\part?[\book: ~ \no: > ]
```
- The `part`s are listed by querying all parts of same `book` ordered by their `no` in ascending order.

A `part` would be:
```latex
\part[Part One
  \no #1
  \book Nineteen Eighty-Four
]
\chapter?[\book ~ \part ~ ]
```
- A order list of content is included where _it_ is the `chapter` pair and that has a `book` pair with same value as this `+book` and a `no` pair used to sort the included documents by ascending value.

Alternatively the parts might be described _embedded_ within the book.

```latex
\book[
  \title    Nineteen Eighty-Four
  \author   George Orwell
  \language English
]
\part[Part One]
\chapter?[\book ~ \part ~]

\part[Part Two]
\chapter?[\book ~ \part ~]
```
- `part`s are declared as embedded declarations. They do not define a `no` pair. This is auto-incremented by `part`s occurring in the parent declaration. That `no` is a special auto-incrementing pair is done by deriving it from a `inc` _master_ pair.
- the `chapter`s of a part are those with same `book` and `part`. How `book` and `part` are identified is also derived from the pairs. A pair can extend `unique` to indicate that it is known to be a unique (globally unambiguous) value. If such pair does not exits a `name` extending pair is use such as `title` is. These must not be unique but are expected to in context. What context here just means that e.g. a `chapter` refers to the title by the attribute `book` and `title` is the name of a `book` (not a `car` or such). So if two books have that title we get a clash.

```latex
\chapter[Chapter 1 \no #1 \part #1 \book Nineteen Eighty-Four]
\paragraph

It was a bright cold day in April, and the clocks were striking thirteen. Winston Smith, his chin nuzzled into his breast in an effort to escape the vile wind, slipped quickly through the glass doors of Victory Mansions, though not quickly enough to prevent a swirl of gritty dust from entering along with him.
  
\paragraph

The hallway smelt of boiled cabbage and old rag mats. At one end of it a coloured poster, too large for indoor display, had been tacked to the wall. It depicted simply an enormous face, more than a metre wide: the face of a man of about forty-five, with a heavy black moustache and ruggedly handsome features. Winston made for the stairs. It was no use trying the lift. Even at the best of times it was seldom working, and at present the electric current was cut off during daylight hours. It was part of the economy drive in preparation for Hate Week. The flat was seven flights up, and Winston, who was thirty-nine and had a varicose ulcer above his right ankle, went slowly, resting several times on the way. On each landing, opposite the lift-shaft, the poster with the enormous face gazed from the wall. It was one of those pictures which are so contrived that the eyes follow you about when you move. BIG BROTHER IS WATCHING YOU, the caption beneath it ran.
```

How are the pairs for books defined itself? Here we do encode what we belief is common about the type of document.

```latex
\text[
  \type    book
  \above   part, chapter
  \expect  title
  \expect  author
  \expect  ISBN
]

\text[
  \type    chapter
  \below   book, part
  \above   heading, section, paragraph
  \default paragraph
  \expect  heading
]

\text[
  \type   heading
  \above  []
  \expect []
]

\meta[below   \kind below]
\meta[above   \kind above]
\meta[expect  \kind expect]
\meta[default \kind default]
\meta[bare    \kind bare]

\meta[author   \kind name]
\meta[title    \kind name]
\meta[no       \kind inc]
```

It has to be remembered that the notation is about text documents and their content (`text`) and meta data (`meta`). If one would want to have a document about an author as wikipedia would have the document type is not `author` but [[wiki|Example-2:-A-Wiki]];

A longer version of the example:

```latex
\book[
 \title         1984
 \author        George Orwell
 \type-of-work  Novel
 \genre         Negative utopian, or dystopian, fiction
 \language      English
 \publisher     Harcourt Brace Jovanovich, Inc.
 \narrator      Third-person, limited
 \protagonist   Winston Smith
 \setting-time  1984
 \setting-place London, England
 \tense         Past
]

\part[Part One]
\chapter[Chapter 1]
It was a bright cold day in April, and the clocks were striking thirteen. 
Winston Smith, his chin nuzzled into his breast in an effort to escape the vile wind, 
slipped quickly through the glass doors of Victory Mansions, 
though not quickly enough to prevent a swirl of gritty dust from entering along with him.

The hallway smelt of boiled cabbage and old rag mats. 
At one end of it a coloured poster, too large for indoor display, had been tacked to the wall. 
It depicted simply an enormous face, more than a metre wide: the face of a man of about forty-five, 
with a heavy black moustache and ruggedly handsome features. 
Winston made for the stairs. It was no use trying the lift. 
Even at the best of times it was seldom working, and at present the electric current

...

\slogan[WAR IS PEACE]
\slogan[FREEDOM IS SLAVERY]
\slogan[IGNORANCE IS STRENGTH]

...

Suddenly he began writing in sheer panic, only imperfectly aware of what he was setting down. 
His small but childish handwriting straggled up and down the page, 
shedding first its capital letters and finally even its full stops:

\letter{
April 4th, 1984. Last night to the flicks. All war films. 
One very good one of a ship full of refugees being bombed somewhere in the Mediterranean. 
Audience much amused by shots of ...
}

...

\chapter[Chapter 2]
As he put his hand to the door-knob Winston saw that he had left the diary open on the table. 
DOWN WITH BIG BROTHER was written all over it, in letters almost big enough to be legible ...
```