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
There should be no more than 1 empty line between two lines of code.

#### Invalid whitespace
This error indicates that there are invisible whitespace characters in your code. These characters never have any useful purpose and often are inserted by some editors.

#### Mixed spaces and tabs
In Liferay, we use tabs for indentation. This error means you have a space in your indentation.

### CSS
#### Sort Properties
All CSS properties and `@includes` should be alphabetized.

#### Hex should be all upppercase
The format for the letters in hex colors should always be uppercase. So `#FFF` is correct, but not `#0cc`.

#### Hex can be shortened
This error means that your hex code can be shortened to 3 characters instead of 6. This is because in CSS, hex colors are actually 3 units of 2 characters, such as `#FF 00 CC`, and if the 2 characters in the group are identical, they can be shortened to `#F0C`.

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

#### Treat `var` as block scoped
[ESLint Rule Documentation](http://eslint.org/docs/rules/block-scoped-var)

#### Format braces
[ESLint Rule Documentation](http://eslint.org/docs/rules/brace-style)

#### No trailing commas
[ESLint Rule Documentation](http://eslint.org/docs/rules/comma-dangle)

#### Format comma spacing
[ESLint Rule Documentation](http://eslint.org/docs/rules/comma-spacing)

#### Place commas at the end
[ESLint Rule Documentation](http://eslint.org/docs/rules/comma-style)

#### Return a consistent value
[ESLint Rule Documentation](http://eslint.org/docs/rules/consistent-return)

#### Always use `instance` as an alias for `this`
[ESLint Rule Documentation](http://eslint.org/docs/rules/consistent-this)

#### Always use braces
[ESLint Rule Documentation](http://eslint.org/docs/rules/curly)

#### Use dot notation
[ESLint Rule Documentation](http://eslint.org/docs/rules/dot-notation)

#### Maintain consistent indentation
[ESLint Rule Documentation](http://eslint.org/docs/rules/indent)

#### Keep consistent property spacing
[ESLint Rule Documentation](http://eslint.org/docs/rules/key-spacing)

#### Use parenthesis when using `new`
[ESLint Rule Documentation](http://eslint.org/docs/rules/new-parens)

#### Use array literals to create dense arrays
[ESLint Rule Documentation](http://eslint.org/docs/rules/no-array-constructor)

#### Don't use `arguments.callee`
[ESLint Rule Documentation](http://eslint.org/docs/rules/no-caller)

#### Don't set the catch param to an existing variable
[ESLint Rule Documentation](http://eslint.org/docs/rules/no-catch-shadow)

#### Don't assign variables in conditions
[ESLint Rule Documentation](http://eslint.org/docs/rules/no-cond-assign)

#### Don't use `console.*`
TODO
[ESLint Rule Documentation](http://eslint.org/docs/rules/no-console)

#### Don't use constant expressions in conditions
[ESLint Rule Documentation](http://eslint.org/docs/rules/no-constant-condition)

#### Don't use invisible characters in a regular expression
[ESLint Rule Documentation](http://eslint.org/docs/rules/no-control-regex)

#### Don't use `debugger`
[ESLint Rule Documentation](http://eslint.org/docs/rules/no-debugger)

#### Don't try to delete variables
[ESLint Rule Documentation](http://eslint.org/docs/rules/no-delete-var)

#### Don't create duplicate arguments
[ESLint Rule Documentation](http://eslint.org/docs/rules/no-dupe-args)

#### Don't create duplicate keys
[ESLint Rule Documentation](http://eslint.org/docs/rules/no-dupe-keys)

#### Don't duplicate case labels
[ESLint Rule Documentation](http://eslint.org/docs/rules/no-duplicate-case)

#### Don't place a return value in an else
[ESLint Rule Documentation](http://eslint.org/docs/rules/no-else-return)

#### Don't use empty character classes in regex
[ESLint Rule Documentation](http://eslint.org/docs/rules/no-empty-class)

#### Don't use empty labels
[ESLint Rule Documentation](http://eslint.org/docs/rules/no-empty-label)

#### Don't use eval
[ESLint Rule Documentation](http://eslint.org/docs/rules/no-eval)

#### Don't overwrite exception param
[ESLint Rule Documentation](http://eslint.org/docs/rules/no-ex-assign)

#### Don't extend native objects
[ESLint Rule Documentation](http://eslint.org/docs/rules/no-extend-native)

#### Don't bind functions unnecessarily
[ESLint Rule Documentation](http://eslint.org/docs/rules/no-extra-bind)

#### Don't cast to boolean unnecessarily
[ESLint Rule Documentation](http://eslint.org/docs/rules/no-extra-boolean-cast)

#### Don't use fallthrough's in switch statements
[ESLint Rule Documentation](http://eslint.org/docs/rules/no-fallthrough)

#### Don't overwrite a function declaration
[ESLint Rule Documentation](http://eslint.org/docs/rules/no-func-assign)

#### Don't use implied `eval()`
[ESLint Rule Documentation](http://eslint.org/docs/rules/no-implied-eval)

#### Comments must come on their own lines
[ESLint Rule Documentation](http://eslint.org/docs/rules/no-inline-comments)

#### Don't use function declarations internally
[ESLint Rule Documentation](http://eslint.org/docs/rules/no-inner-declarations)

#### No invalid regular expressions
[ESLint Rule Documentation](http://eslint.org/docs/rules/no-invalid-regexp)

#### No irregular whitespace
[ESLint Rule Documentation](http://eslint.org/docs/rules/no-irregular-whitespace)

#### Don't use the `__iterator__` property
[ESLint Rule Documentation](http://eslint.org/docs/rules/no-iterator)

#### Don't give labels existing variable names
[ESLint Rule Documentation](http://eslint.org/docs/rules/no-label-var)

#### Don't use labels
[ESLint Rule Documentation](http://eslint.org/docs/rules/no-labels)

#### Don't nest blocks unnecessarily
[ESLint Rule Documentation](http://eslint.org/docs/rules/no-lone-blocks)

#### Don't use an `if` as the only statement in an else block
[ESLint Rule Documentation](http://eslint.org/docs/rules/no-lonely-if)

#### Don't create functions in loops
[ESLint Rule Documentation](http://eslint.org/docs/rules/no-loop-func)

#### Don't mix tabs and spaces
[ESLint Rule Documentation](http://eslint.org/docs/rules/no-mixed-spaces-and-tabs)

#### Don't use multiple spaces in expressions
[ESLint Rule Documentation](http://eslint.org/docs/rules/no-multi-spaces)

#### Don't create multiline strings
[ESLint Rule Documentation](http://eslint.org/docs/rules/no-multi-str)

#### Don't use extraneous newlines
[ESLint Rule Documentation](http://eslint.org/docs/rules/no-multiple-empty-lines)

#### Don't reassign native objects
[ESLint Rule Documentation](http://eslint.org/docs/rules/no-native-reassign)

#### Don't negate left operand of `in` operator
[ESLint Rule Documentation](http://eslint.org/docs/rules/no-negated-in-lhs)

#### Don't use nested ternaries
[ESLint Rule Documentation](http://eslint.org/docs/rules/no-nested-ternary)

#### Don't create functions with the `Function` constructor
[ESLint Rule Documentation](http://eslint.org/docs/rules/no-new-func)

#### Use Object literals to create objects
[ESLint Rule Documentation](http://eslint.org/docs/rules/no-new-object)

#### Don't call new on primitive wrapper objects
[ESLint Rule Documentation](http://eslint.org/docs/rules/no-new-wrappers)

#### Don't call certain global objects as functions
[ESLint Rule Documentation](http://eslint.org/docs/rules/no-obj-calls)

#### Don't use octal literals
[ESLint Rule Documentation](http://eslint.org/docs/rules/no-octal)

#### Don't use octal escapes
[ESLint Rule Documentation](http://eslint.org/docs/rules/no-octal-escape)

#### Don't use `process.exit()`
[ESLint Rule Documentation](http://eslint.org/docs/rules/no-process-exit)

#### Don't use `__proto__`
[ESLint Rule Documentation](http://eslint.org/docs/rules/no-proto)

#### Don't redeclare variables
[ESLint Rule Documentation](http://eslint.org/docs/rules/no-redeclare)

#### Don't use spaces in regular expressions
[ESLint Rule Documentation](http://eslint.org/docs/rules/no-regex-spaces)

#### Don't assign variable in `return` statement
[ESLint Rule Documentation](http://eslint.org/docs/rules/no-return-assign)

#### Don't use comma operator
[ESLint Rule Documentation](http://eslint.org/docs/rules/no-sequences)

#### Don't overwrite restricted names
[ESLint Rule Documentation](http://eslint.org/docs/rules/no-shadow-restricted-names)

#### Don't use spaces in function calls
[ESLint Rule Documentation](http://eslint.org/docs/rules/no-spaced-func)

#### Don't use sparse arrays
[ESLint Rule Documentation](http://eslint.org/docs/rules/no-sparse-arrays)

#### Don't use trailing spaces at the end of lines
[ESLint Rule Documentation](http://eslint.org/docs/rules/no-trailing-spaces)

#### Don't use undefined variables
[ESLint Rule Documentation](http://eslint.org/docs/rules/no-undef)

#### Don't initialize a variable to `undefined`
[ESLint Rule Documentation](http://eslint.org/docs/rules/no-undef-init)

#### No unreachable code
[ESLint Rule Documentation](http://eslint.org/docs/rules/no-unreachable)

#### No unused expressions
[ESLint Rule Documentation](http://eslint.org/docs/rules/no-unused-expressions)

#### Don't use `with` statements
[ESLint Rule Documentation](http://eslint.org/docs/rules/no-with)

#### Don't use parenthesis around functions
[ESLint Rule Documentation](http://eslint.org/docs/rules/no-wrap-func)

#### Use the operator assignment shorthand
[ESLint Rule Documentation](http://eslint.org/docs/rules/operator-assignment)

#### Don't use double quotes for string literals
[ESLint Rule Documentation](http://eslint.org/docs/rules/quotes)

#### You must pass a radix to `parseInt`
[ESLint Rule Documentation](http://eslint.org/docs/rules/radix)

#### You must use semicolons
[ESLint Rule Documentation](http://eslint.org/docs/rules/semi)

#### Place spaces after semicolons
TODO
[ESLint Rule Documentation](http://eslint.org/docs/rules/semi-spacing)

#### Sort variables
[ESLint Rule Documentation](http://eslint.org/docs/rules/sort-vars)

#### You must have a space following keywords
TODO
[ESLint Rule Documentation](http://eslint.org/docs/rules/space-after-keywords)

#### You must use a space before blocks
TODO
[ESLint Rule Documentation](http://eslint.org/docs/rules/space-before-blocks)

#### Don't place a space before the function parenthesis
TODO
[ESLint Rule Documentation](http://eslint.org/docs/rules/space-before-function-paren)

#### Don't use spaces inside of parentheses
[ESLint Rule Documentation](http://eslint.org/docs/rules/space-in-parens)

#### You must place a space around infix operators
[ESLint Rule Documentation](http://eslint.org/docs/rules/space-infix-ops)

#### You must place a space following `return`, `throw`, and `case`
[ESLint Rule Documentation](http://eslint.org/docs/rules/space-return-throw-case)

#### You must place a space after unary operators
TODO
[ESLint Rule Documentation](http://eslint.org/docs/rules/space-unary-ops)

#### Format single line comments
[ESLint Rule Documentation](http://eslint.org/docs/rules/spaced-line-comment)

#### Use `isNaN()`
[ESLint Rule Documentation](http://eslint.org/docs/rules/use-isnan)

#### Valid `typeof`
[ESLint Rule Documentation](http://eslint.org/docs/rules/valid-typeof)

#### Don't use Yoda conditions
[ESLint Rule Documentation](http://eslint.org/docs/rules/yoda)