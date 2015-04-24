Liferay has both a rigorous code review process, and strict rules about how code should be formatted, which was why this tool was created in the first place.
This document seeks to communicate the main principles behind the conventions and explain the reasoning for the different source code conventions and why you may have gotten a particular error.

## Principles
There are a few core principles that lie underneath all of the conventions, as arbitrary as they may seem at times.
When developers don't understand the reasoning for certain rules, they are less likely to absorb why those rules are important and less likely to actually apply them, or look for areas where things could be improved to fit the principles.
As a company, the Liferay culture values these things in it's code:

### Consistency
Consistency is the foundation of trust. Code that is different only to be different causes confusion, and wastes time by forcing other developers to think through which pattern they should apply.
If things are consistent, even if they're not ideal, they're easier to fix and improve.
As styles fall in and out of favor, and coding fads come and go, there is a temptation for different developers to code in a certain way. How do you judge if it's worth changing a pattern?
**If it's worth changing, it's worth changing everywhere.**
This keeps us from introducing superficial changes that break convention, and helps ensure the changes we do make are worthwhile.

### Clarity
Code is read far more often than it's written. Our code should be easy enough to understand without comments. Naming should be taken with care, thinking through how other developers will understand the meaning of the code.
Logic should be explicit but concise, and "magic" and "clever" code should be avoided.
Whitespace is your friend, use it smartly to group your code and make it easy to visually scan. Where possible, sort things alphabetically.

### Context
There are times to break specific conventions, and it's all about the context. Languages are different and what is ideal in one is not the same as another.
Code makes a good servant but a terrible master, and ultimately it is here to serve a higher purpose. So in certain situations, such as extremely performance critical contexts or avoiding negative side effects to the user, we should do what is best to accomplish the larger goal.

***

## Conventions & Rules

### Common

#### Has extra newlines
TODO

#### Invalid whitespace
TODO

#### Mixed spaces and tabs
TODO

### CSS
#### Sort Properties
TODO

#### Hex should be all upppercase
TODO

#### Hex can be shortened
TODO

#### Missing integer
TODO

#### Missing newlines
TODO

#### Needs space between comma separated list
TODO

#### Needs space between selector and bracket
TODO

#### Needless quotes
TODO

#### Needless unit
TODO

#### Trailing newlines
TODO

#### Trailing comma in selector
TODO

#### Invalid border reset
TODO

#### Invalid property spacing
TODO

### HTML
#### Anonymous block containers
TODO

#### Sort Attributes
TODO

#### Sort Attribute Values
TODO

### JavaScript
#### Invalid argument format
TODO

#### Invalid bracket format
TODO

#### Invalid function format
TODO

#### Don't pass variables to `Liferay.Language.get()`
TODO

#### Don't use `Liferay.Language.get()` outside of .js files
TODO

#### Debugging statement
TODO

#### Variable declaration needs a newline after it
TODO

#### Don't use `Liferay.provide` in an aui:script block that has a `use="..."` attribute
TODO

#### Trailing or leading spaces in arrays
TODO

#### Invalid spacing between array elements
TODO

#### Catch statement param should be `e`
TODO

#### Empty catch statement formatting
TODO

#### Use dot notation
TODO

#### Constants should be separated by a single new line
TODO

#### Format multiline variables
TODO

#### Format `Liferay.provide()`
TODO

#### Each variable should have it's own var statement
TODO

#### Unnecessary semicolon
TODO

#### Variable/property names should not start with `is`
TODO

#### No undefined variables
TODO

#### Don't use variables before they're defined
TODO

#### Sort constants
TODO

#### Sort methods/properties
TODO

#### Sort modules in requires array
TODO

#### Format unary operators
TODO

#### Format single line comments
TODO

#### Use `isNaN()`
TODO
