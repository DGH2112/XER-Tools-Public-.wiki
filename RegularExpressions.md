# Regular Expressions

With regular expressions you can search for plain text but what makes regular expressions powerful their ability to match patterns. For instance, if you want to search for a word ending with a number you can using the following expressions:

\[a..z\]+\\d+

This looks for one or more (the plus sign) letters between "a" and "z" followed immediately by one or more numbers between "0" and "9".

## Syntax

Below is a quick regular expression reference:

| Pattern | Description |
| --- | --- |
| \^ | Matches a start |
| $ | Matches an end |
| \[...\] | Character class - match one of the characters defined within the square brackets |
| \[\^...\] | Negated Character class |
| (...) | Grouping - used to group expressions for repeats or options |
| . | Any single character |
| \\b | Used to define a word boundary (start or end) |
| \\d | Matches any single number |
| \\D | Anything NOT \\d |
| \\n | New line character |
| \\r | Carriage return character |
| \\s | Matches any whitespace including line-breaks in multi-line mode |
| \\S | Anything NOT \\s |
| \\t | Tab character |
| \\w | Matches any single character, number or underscore |
| \\W | Anything NOT \\w |
| \\Q...\\E | Literal text span |
| \\char | Used to escape a regular expression character as a literal |
| \\# | Grouping back reference where # in a number |
| \| | Used to delimit option items |
| ? | Matches zero or one of the preceding element (Greedy) |
| ?? | Matches zero or one of the preceding element (Lazy) |
| \+ | Matches one or more of the preceding element (Greedy) |
| \+? | Matches one or more of the preceding element (Lazy) |
| \* | Matches zero or more of the preceding element (Greedy) |
| \*? | Matches zero or more of the preceding element (Lazy) |
| {n,m} | Matches at least n and no more than m preceding elements (Greedy) |
| {n,m}? | Matches at least n and no more than m preceding elements (Lazy) |
| \& | This symbol allows you to AND parts of an expression similar to "\|" allowing you to OR parts of an expression. Note: this is a top level extension I have created on top of the Regular Expression engine so this takes precedence and currently cannot be escaped. |
| \! | If this symbol is out at the start are an part of a regular expression, this will negate that part of the regular expression. Note: this is a top level extension I have created on top of the Regular Expression engine so this takes precedence and currently cannot be escaped as the first character. |


To help explain how the 2 new operators above work consider the below grammar:

\<FilterExpression\> ::= \[ '\!' \] \<RegExExpression\> \[ '\&' \[ '\!' \] \<RegExExpression\> \]\*

where anything in single quotes is a literal character, anything in a pair of square brackets is optional and \<RegExExpression\> is a regular expression.

The inability to escape the \! and \& characters will be look at in the next release.

## Examples

Below are some examples of how to use regular expressions:

| Behaviour | Syntax |
| --- | --- |
| To search for plain text just type the text without any of the symbols defined in the above section. The following will search for the phraseStage F anywhere in the text field. | Stage F |
| If you wanted to search for either of the phrasesStage E orStage F, then there are 2 way to achieve this. The first uses a character class to match eitherE orF and the second allows you to select one or the other from the options either side of the \| (pipe) symbol | Stage \[EF\] Stage E\|Stage F |
| With the above examples, if you were not sure if the is one or more spaces between theStage and theE orF then you can use a combination of the\\s matching operation and the+ repeat operator as follows. | Stage\\s+\[EF\] |
| If you wanted to search for records with piling in them where the activity has been calledPiling orPiles, etc. you could do one of the following (the second version uses a common first portion followed by variations of ending) | piling\|piles\|pile pil(ing\|es\|e) |
| If you wanted to search for word that are withPil and rather than specify all the options you could use the following alpha matching operation | pil\\w+ |
| If you want to search for 2 words (sheet and piling, etc.) that occur in a particular order but you do not know what may appear between then then you can use the following | sheet.\*pil(es\|ing\|e) |
| If you want to match the start of the cell text then you need to use the \^ operator following by the phrase you are looking for | \^Pil\\w+ |
| If you want to match the end of the cell text then you need to use the $ operation preceded by the phrase you are looking for | Pil\\w+$ |
| If you want to search for an empty cell (NULL) then use a combination of the \^ and $ operators as follows | \^$ |
| If you want to search for "Concrete" AND "Bridge" AND "Pier" you can put these in any order with an "\&" sign between them. | concrete\&bridge\&pier |



***
_Created with the Personal Edition of HelpNDoc: [HelpNDoc's Project Analyzer: Incredible documentation assistant](<https://www.helpndoc.com/feature-tour/advanced-project-analyzer/>)_
