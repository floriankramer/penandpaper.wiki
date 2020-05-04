# Wiki Design

## Goal
The goal of the wiki is to provide the gm with a world and story building toolkit. It's primary purpose is the creation of the campaign. To this end is has to be able to hold a variety of entities, such as cities, countries, religions, people, monsters and more. 

## Architecture
The wiki consists of a tree of entries. An entry consists of a unique id, a set of attributes and a body in the form of markdown text. The wiki also provides several forms of data agglomeration and filtering.

### Id
The id of an entry is a url-compatible string. It may only contain [a-zA-Z0-9_-]. The id uniquely identifies an article. No two articles may ever share an id.

### Attributes
Attributes allow storing structured data for entries. An attribute consists of an entry id, a predicate and a value. The predicate as well as the value can be any string. The value will be interpreted as markdown. Attributes are identified by the combination of all three of their properties, and only have to be unique in regard to the combination of all three. For example the attributes `Steve - Speaks Language - English` `Steve - Speaks Language - French` may both exists in the same wiki.

Attributes can be marked as inheritable, as dates and as informational. Inheritable attributes also apply to children of their entry. That is, given an entry `parent` and an entry `child` the child will have all attributes applied to it that the parent marks as inheritable. The attributes are then also inherited by children of that child in the same style. If the child defines an attribute with the same predicate as an inheritable attribute of the parent the child no longer inherits any attribute with that predicate.

Informational attributes are used by the Context Information service to summarize entries.

Dates expect their value to be a date (see Special data types) and provide the timeline service with its data source.

#### Special data types
Certain values of attributes can be interpreted by the wiki. These Are

| name | template | function |
| --- | --- | --- |
| date | `x.x.x x:x:x` | A date is a sequence of numbers seperated by any of [.: -/]. For purposes of ordering the numbers are considered to be in decreasing significance |

#### Reserved Attributes
These following attributes are used by the wiki to provide its services. All of these may be defined by the user
* text
    * Stores the body of the entry
* parent
    * Used to express the entry tree
* date
    * Adds a reference to the timeline
* date of birth
    * Adds a reference to the timeline
* date of death
    * Adds a reference to the timeline
* name
    * The human readable name that should be used primarily for this entry. Has to be unique. If it is not unique the implementation may choose any one of the names interchangeably.
* alias
    * An alias for the entry. This will never be used when the entries name needs to be displayed anywhere, but allows the auto completion to recognize the entry by another name.

### Body
The body of an entry consists of markdown with several extensions:
* A link of the form `[<id>:<predicate>]` inserts the value of all attributes of the entry with the given id if they match the predicate. The values are separated by commas.

## Additional Services
To facilitate easier work with the wiki the wiki provides several additional services which are merely functions of its contents.

### Timeline
This service produces an ordered list of entry names and separators. The list only contains entries with one of reserved date attributes. The list is ordered by date in descending order (oldest event first). Two neighboring entries are separated by a separator. This separator has a magnitude and a count. The magnitude is equal to the index of the first field of the two entries dates in which they differ. The count is the magnitude of that difference.

The timeline service allows for filtering results based upon the existence of attributes with a given predicate and optionally a given value and based upon a minimum and maximum date.

### Article Search
The article search returns a sorted list of article ids and names. The list is sorted by a rank in descending order. The article search  allows for filtering results based upon the existence of attributes with a given predicate and optionally a given value.

The search also provides a quicksearch endpoint, which uses articles ids, names and aliases for search.

### Auto Completion
The auto completion service allows for completing entriy ids and predicates. It takes a context inf the form of a string and tries to find an article / predicate that would replace part of the string. It does this by splitting the context into words, and then first looking for completions for the last word, then for the last two, using more words until the entire context is matched. This allows for matching multiple words.

When completing entries any mention of an articles name, id or any alias should match the articles id.

The completion of entries and predicates are fully separated.

### Context information
This service returns a list of sets of attributes given an entry. The Returned attributes are those marked as interesting in any parent of the entry. They are ranked based upon the distance of their source entry to the given entry. For example, an entrie's parent's attributes will be ranked higher than that parent's parent's attributes. This list also includes the interesting attributes of any entry linked in any of the entries attributes or its body. These additional attributes are ranked lower than all of the parent's attributes, and may among themselves be ranked in any order.