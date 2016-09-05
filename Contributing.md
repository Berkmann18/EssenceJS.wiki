Anyone who has at least a basic understanding of JS and a minimum of experience in it is free to contribute.

In order to contribute, you must follow the rules below:

# Coding style (mix of [Google](https://google.github.io/styleguide/javascriptguide.xml) and [Standard](https://github.com/feross/standard))
- Charset: UTF-8
- New lines: preferrably LF
- Indentation: tabs (1 tab per block)
e.g:
```JS
if (...) {
    //...
    if (...) {
       //...
    }
}
```
- No trailing white space
- Naming: preferrably camel-case or uppercase for acronyms (e.g: XHR)
- Object declaration: literals (aside from expectional cases like new Array(len))
- Quotes: preferrably double
- 1 line statements: fine (except if it's excessively long and can be broken down)
- Equality: === and !== whenever possible
- Space between brackets and keywords/number: always outside (except for functions/methods) an no need inside
- Semicolon: always but can be ommited for each last statements of each scope
e.g:
```JS
return myFunction(x, y) + (z % y);