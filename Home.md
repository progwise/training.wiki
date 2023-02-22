Welcome to the training wiki!

This is a good starting point for new developers to learn.

# What's missing

* turborepo
* pnpm
* nextjs
* Tailwind CSS

# Prerequisites

* **HTML/CSS** is the foundation somehow. Learn it using https://www.freecodecamp.org/learn/responsive-web-design/ 
* **Javascript** is the foundation too. Learn it using freecodecamp
  * https://www.freecodecamp.org/learn/javascript-algorithms-and-data-structures/#basic-javascript
  * https://www.freecodecamp.org/learn/javascript-algorithms-and-data-structures/#es6
  * https://www.freecodecamp.org/learn/javascript-algorithms-and-data-structures/#basic-data-structures
  * https://www.freecodecamp.org/learn/javascript-algorithms-and-data-structures/#basic-algorithm-scripting
  * https://www.freecodecamp.org/learn/javascript-algorithms-and-data-structures/#functional-programming
  * https://blog.logrocket.com/async-await-in-typescript/

* **Typescript** is the language we will use most of the time
  https://www.typescriptlang.org/docs/handbook/typescript-in-5-minutes.html

# Dictionary

* **Transpiler / to transpile**
  Transforming Javascript or Typescript code into Browser-readable Javascript code.
* **Compiler / to compile**
  Transforming source code in some programming language into Machine Code that could be executed by the computer processor or some intermediate abstracted processor like it is the case in Java, C#

# Case Styles
There are different kinds of casing styles: Camel, Pascal, Snake, and Kebab Case. Elaborated info on:
  * https://chaseadams.io/posts/most-common-programming-case-types/

* **React conventions**
  * Class Names and exported component function names are written in PascalCase.
  * Method are written in camelCase.
  * A method is a function inside a component.
  * Parameter names are written in camelCase.
  * Constant names and variable names are written in camelCase.
  * Constant names for primitive types that will not change over time should be written in ALL_CAPS_SNAKE

```
const major = { firstName: 'John', lastName: 'Deer' }
const MAX_VAL = 47
const ATTR_NAME_KEY = 'Identifier'
const [ counter, setCounter ] = useState(0)
```
