### Insight
There are far more aspects, dimensions, categories and other ways to look at data to cluster it to 
information than any very specific system could reflect and be easily usable by an untrained user.
Thus, the basis has to be very simplistic but allow to build any kind of way to look at textual data 
that clusters it to useful information.

### Basis
The following describes a simple base system that distinguishes 3 and a half things. 
Everything else would be explained to the system through these terms and other terms build on top of them.

1. There is _it_: its body (this is **text**)

2. There are (references to) _other things_:

This is _about it_: It answers questions such as...
- how it came to be (origin, version)
- what it is (and what it is not)
- what and how to think about it

and 

- how it is related to other things (in different ways of relation)

(all this is **con-text**)

### Explanation by Example
How it came to be
- origin of author, time, location
- genesis of version, predecessor, influences

What it is?
- visually 
- formally (formality)
- contentual
- technically (technicality)
- applicably (applicability) (what it is good/used for; an area of application)

What or how to think about it?
- intent of the author
- critics, reviews, beliefs?

How it is related to other things?
- There are connections between relations to other things
- Finally such references can be connected to each other.

As an example the who and the what, who beliefs what.

		[impression: beauty, subject: jan] 

`jan` has an `impression` of `beauty` about _it_. 


## A Model

		[body: 
			this is a beautiful message
			in multiple
	
			lines, with whitespace and comma
			,
			???: [impression: beauty, origin: [author: jan]] 
			origin: [author: jan, year: 2014]
			meaning: [author: jan, body: this acts as an example]
		]

separated by comma, a block is ended by having a common on a line of its own.

how to express that a tag is 
* _it_
* about _it_
* how _it_ related to the _other_
maybe:
* how it is _composed_ out of other things

assuming each tag has one of these types the structure is clear

		it
			about-it: [it ...]
			how-it-relates [it ...]

how to explain the three different kinds? have a master control term?

		[
			it: ,
			on: ,
			rel: ,
		]

- `it` is content
- `on` is about it
- `rel` is related to it

(key point is that the value can be left out saying - I don't know this in terms of a value but might be able to describe it in terms of other things)
so we have these things that are related to a system or part of it but we don't
know what they are either. nevertheless they are; and so we can refer to them 
as a fix-point. The rest is convention. 

and how to compose documents out of these?

		[
			!book: 
						The birth and death of wiki
			,
			chapter: [no: 1, book: .]
		]

- `book` is marked as _it_ (of that document). 
- as `chapter` is also a content tag (it is derived from `it`) the second pair implicitly describes something that should be included. But instead of giving a _key_ a term describes how to find it. It has a pair with the same `.` `book` pair and a `no` pair with value one.

The document for chapter 1 could look like:

		[
			book: The birth and death of wiki
			!chapter: 
								caption of chapter 1
			,
			no: 1,
			paragraph: fo bar
			paragraph: baz
			]
		]
			

It could be like this: if content is defined in terms of its properties and none
of them is a wild-card `?` than it should be a single match or it is considered 
incomplete and is not included but made a choice.
If on the other hand there is a wild-card than it is a list. 
here it gets interesting having different semantics for lists, sets or sorting
and how to include them (listing, plain, bullets, def-list)
On the other hand sets could be used to distinguish single value from multiple.

		[foo: { bar, baz }]

or use `(` and `)` for grouping and have `[{}]` available for values. 
- use `.` _this_ (refers to pair on the outer group with same name)
- use `>` or `<` to mark a property we want to order by asc/desc
- also allow ranges of numbers (like `1-3`) to select many in order including `*` to mean any
- also allow sets/lists `{1 2 3 4 5}` or `[1 2 3 4 5]` (ambiguity problem because of `[]`?)
		
		[
			book: The beauty and the beast,
			chapter: [book: ., no: >]
		]

the sequence in which those are given is the sequence of order appliance.
- use `#` to insert the count/amount of something inline 

		[body: there are #{book: ., unit: chapter} chapters]

- use `{}` to do in-line things like links and counts.
- have a marker (e.g. `!`) for the key that makes the unit, like chapter for a chapter of a book (this is just required when there are multiple content blocks that are not includes)
- how to cherry-pick pairs from an include or transform it before it is included?

### Processing
That is the answer to the question of how to transform content when it is included.
Transformations could mean to filter, to extract, to decorate or rewrite.
The main problem is to keep transformation flexible although they are descriptive. 
That means there must be a fix set of supported transformation that can be applied.
What and how they are applied is described within the include-term.

### Special Keys
Special keys are pairs with a special semantic that is known to the system.
Examples are `unique` or `inc`. These are _transfered_ to other keys by them extending the system defined key with the special semantic. 

There could also be a `default` base key that is _inferred_ when no key is specified but a value is slitted in multiple blocks by a empty line. For example to have multiple `paragraph`s in a `section` or `chapter` one just writes the text...
(although this is a bit different as the _default_ is more an assigned pair in the definition of the key)

```
chapter: [
  title: Chapter 1

  This is the first paragraph

  This is the second. We do not write keys in front of them but as they are divided from the beginning of another value it is interpreted as being a new value without a key specified what than assumes the default key of the type of pair specified, here `chapter`. So the definition of a `chapter` states that `paragraph` is the `default` and that is why it is added.
]
```
### Lists
A include from a query has to point out how the result should be presented in
terms of a concept. However as a default ordered searches use enumerated 
listings, the others bullet lists. But how to make tables where the attributes
can be picked from the result objects, and declarations list?

### Output & Formatting

Have a 4th base key for _inline_ terms.
Further attributes take care of the parsing and rendering description so that
a system that expects certain attributes can use them to apply rendering. 

		[inline: bold,
			markup: *,
			tag: b
		]

		[inline: code,
			markup: `,
			tag: code
		]

		[inline: emphasis,
			markup: _,
			tag: em
		]

### Views
A third root element could be `view` or `style` or `layout`. 
This data describes how a certain view looks. For example the RFC text style would be

```latex
\view[
  \type RFC
  \kind text
  \linelength 72
  \headerspace 1
  \parmargin 4 1
  \parindent 0  
  ...
]
```
This is a formal description how to format the RFC target.
Surely a text processor must support quite some options to allow configuration to match the RFC style.
Yet the presentation is an aspect on its on. It is neither text nor an information about the text. Presentation is a choice of the reader not the writer. The same information given as text and meta can be viewed in different formats dependent on the readers preferences. But the writer might give a view as a suggestion on how (s)he intended the information to be viewed or how it is viewed best in the writers opinion. 