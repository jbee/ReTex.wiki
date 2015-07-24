Documents have the ability to query the information in scope and include the result in the document.
Obviously information can be presented in many ways like lists, tables and so on. 
Expanding on the idea that a text elements in such case has to describe what data it is interested in and in what form it seams just natural to have basic templating abilities.

How to describe that data should be extracted by a query? A list of properties:
```
[ a b c ]
```
Information might also be structures. There one uses a nesting:
```
[ a { b [ ba bb ] } c ]
```
`b` is a structure containing `ba` and `bb`. This can be continued as deep as needed.

But templating violates the idea of data documents as information is formatted in a certain way without allowing a renderer to understand it. Or other way around: Templating just makes sense as long as a renderer still has the ability to make sense of the information. 
Templating should more be a simple form of rendering where the output is also text-based like any form of transformation to text formats like HTML etcetera.