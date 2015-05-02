* Its more uniform than XML as it does not have 2 main concepts of attributes 
  and tags but only that of key value pairs where the value again can be a 
  pair and so forth. Also keys are based on other keys and thereby get a meaning
  mostly in terms of 3 categories: it/about it/related to it

* everything is just a document. documents that describe a key are only special
  in the way that the have a special relation `based-on` that connections them
  to their parent and thereby to one of the types of tags.

### Proof of Concept
A good test to see if includes are powerful enough is when they allow to 
specify a _table of contents_ in terms of a query. 

		toc: [book: . , chapter: ?](
			chapter=>[chapter, section], 
			section=>[section, paragraph],
			paragraph=>[paragraph]
		) 

  this must support recursive filtering as we also want sections in chapters
  and so forth. Idea in the example is that the matching document is filtered
  by the keys. If a key occurs just the pairs with keys on the right are kept
  if they again match a mapping they are mapped and so forth. 

It would be better to have a declarative way that describes the goal not the way
to get there.

		toc: [book: . , chapter: ?](
			[no:, chapter:, 
				[no:, section:,
					no:, paragraph:]]
		)