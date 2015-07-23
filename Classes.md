The topmost element of each document should have a meta element of type `class` that connects the document with a single document that 
- either declares the used elements (derived `text and `meta`)
- or refers itself to other documents that do so

The references are GUIDs that should refer to an online resource that defines the current version of the definitions. The reference can include a revision for backwards compatibility but does not have to.
Also a text system might cache such definitions locally when resolving them and to provide a snapshot view use in connection with certain documents.

So classes are effectively sets of references to the sources that describe the used element types. This way one can change the interpretation of a document at a single place and allow to customize classes by taking an existing one and changing those references or declarations that one want's to have differently. It is way less confusing to have those things in one place instead of pulling in namespaces into the content documents themselves like XML does.