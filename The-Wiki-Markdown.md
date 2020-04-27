# The Wiki Markdown
The wiki supports a subset of markdown, with some wiki specific extensions that interact with attributes. For the full description of markdown refer to https://daringfireball.net/projects/markdown/syntax
The following features are supported:

##### Headings
Headings are supported, but only the version using hashes. E.g.
`## Heading ##` or `## Heading` for an h2 heading. The number of hashes controls the level of the heading (h1 through h6)

##### Lists
Both ordered and unordered lists are supported. Ordered Lists use the following syntax:
```
1. First item
1. Second Item
with more than one line
   and some funky indentation
100. Third item
```
The number used for the list mark doesn't matter, the lists will be numbered automatically. A list mark may not be indented by more than 3 spaces. Nested lists are not yet supported. Unordered lists work the same, but use one of `+` `*` `-` as their list mark.

##### Links
Links to other articles `[Link Text](Article_id)` are supported and support autocompletion. To autocomplete a link, type the id, name or alias you want to use as the link text and press space (e.g. `Midga `). Matching entries will then be suggested.

##### Attribute References
You can reference the value of an attribute of any entry in the text. The syntax is based upon the link syntax `[<id>:<predicate>`]. The reference will be replaced with a list of all values for that predicate for the given id, or an error if the id, or the predicate on the id do not exist. Refernces are autocompleted if the opening brace (`[`) has already been typed an space is pressed. (e.g. `[Midgard: `) should autocomplete all attributes of midgard.