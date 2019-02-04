# Component Based UI

JSX is a syntax extension to JavaScript. JSX produces React elements and looks a lot like html or a templating language like handlebars but its better. React uses loosely coupled components that each contain logic and markup.

### Syntax
* Wrap codeblocks in parenthesis to avoid automatic semicolon insertion. 
* You can use it inside of if statements or for loops, assign variables, accept it as arguments and return it from a function. 
* Use a set of curly braces {} to embed javascript in an attribute. 
* JSX uses camelCasing naming conventions in place of HTML attribute names i.e. id becomes idName
* JSX tags can have children 

### React Elements
```
const element = (
  <h1 className="greeting">
    Hello, world!
  </h1>
);
```
is identical to this expression:
```
const element = React.createElement(
  'h1',
  {className: 'greeting'},
  'Hello, world!'
);
```