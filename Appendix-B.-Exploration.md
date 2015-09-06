## What is a document?
A document is a set of ties. 

		hello-world :
			doctype: "HTML"
			body: "<h1>hello world</h1>"
			version: v1
			manual:
			example:
			usage: getting-started
			
In fact a document is also a set of ties as tie declaration itself so
there are just documents tied together. So another name would be better.

If it is not a set but a list one could have multiple bodies and includes to
make the content. also those ties that are non-content like should have set 
semantics somehow. maybe implicitly as they do not have the content tie.

list would also allow to stick annotation to just parts of text by having them
appear right before the text element. The question remains how overall pairs
are separated from those connected to the successive pairs.

what if we make it: a document is a list of groups of pairs? 
within each group annotation apply to everything.
one group (first) is the overall _document_ group.

### Ties

#### Type
Types of annotations about Information

A tie says something about

* context (literature, guidebook, survival, conversation)
* content (Kind of section/segment? title, abstract, ...; language)
* form (doctype, ...)
* usage (verbs...)
* verifiability (informative vs. opinionated)
* meta (the build in ties)
* application: (a form of context?)
* data? 

- where to put "cite"/"quote" ?
- where to put version

there is an unresolved duality between content and annotation. 
Some ties are context, some annotations about the kind of context. this
needs to be resolved. 

-> value: content | term (an annotation)

#### Version
Is this a tie?

#### Template
Is this a tie or a type?

Kinds of templates
- Information-Structure (for a letter, article, etc., quite open about ties)
- Layout-Template (how to show a information structure, makes choices of ties)

#### Significance
Low, Medium, High, Highest

In connection with `verifiability` it refers to how objective information is

#### Value
* none (flag)
* tie
* word
* text
* set of ties | words
* list of ties | words

### Cardinality
* one
* many (a document can have many ties of same (this) type)

### Example Ties

#### Type

		type 	-- type: meta
				|- cardinality: one
				|- value: word

- maybe a tie without type is a meta tie implicitly?


#### Book
- How to say that a `book` is a aggregate of information
- How to say that a book is a sequence of chapters or parts?

#### Doctype

		doctype -- type: form
				|- significance: high
				|- cardinality: one
				|- value: word

#### Body

		text	-- type: content
				|- significance: medium
				|- cardinality: many
				|- value: content

		title	-- type: content
				|- significance: highest
				|- cardinality: one
				|- value: content

		chapter	-- type: content
				|- value: order

#### Informative
	
		informative -- type: verifiability
					|- significance: highest
					|- value: none


## What are the applications?
* Ticket System
* Documents (like specs, manuals, ...)
* Letters
* Wikis
* Bookmarks
* Notes
* 43 folders

## How does the system appear/behave?

### Interactive
- document creation from templates
- submission?


-----------------------

# Thoughts
http://en.wikipedia.org/wiki/Text_linguistics

http://en.wikipedia.org/wiki/Literary_technique
http://en.wikipedia.org/wiki/Book_design
Burroughs B5000
## Questions

- Who is the author?
- When was it created?
- What version is it?
- What is the con-text (the text that is _with_ it)
- What is the context of situation (COS)?
- What is the genre (context of meaning)
- What is the text-type? (narrative, descriptive, argumentative, instructive, and comparison/contrast)
- What is the textuality? (Cohesion, Coherence, Intentionality, Acceptability, Informativity, Situationality and Intertextuality)
- What is the coherence? (Causality, Enablement, Reason, Purpose, Time)
- How does the text communicate with the reader? (a bit text-type; does the text treat the reader as a part of the story?)
- What part has it in the origin document (headline, paragraph, part, ...) -> 
	- what is the text contentual? headline, paragraph
	- where is the text expected to occur within a story? (prologue, epilogue, intro, body, ... see book design)
- Is is included to compose original text or as a reference?
- What do I see (text, image, code, diagram, ...)
- What are related things/ideas?
- How does something relate to other things/ideas?
