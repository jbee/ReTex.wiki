A query is indicated by appending a `?` to the text element's name.

```latex
\part?[\a b \c d]
```
The key-values pairs describe the query to match.

Selection is based on ranges. Some special values are used to model special search semantics, like _exists_, _not exists_.

The order is indicated by `\order` attribute: `\order [a b c d] [+ - + +]`.
The value of an order are two list, first giving the attribute name sequence to order by, second (optional one) the direction, `+` being ascending, `-` being descending. 

Like the `{ ... }` hold the body of text data they define the template for a query. 
```latex
\part?[]{\no. \name[\fn short \len 30] \par?[]{\0[\fn count]}}
```
The above would output a list of all parts with their number and name. Name is shortened to maximum of 30 characters. So in the template body one would use option brackets to define transformations.

