###  A React App includes:
* * index.html - Every code that is written goes here and is seen, for example in web browser.
* * index.js - This is where most of the codes are written, including the functional components. Functional components can include several lines of JSX that look similar to HTML.
* * styles.css - This is where your styling is stored.
* * Dependencies - To start with, react-dom and react are the first dependencies. More dependencies keep on adding as you keep on developing your App.

The first syntax that you start to write on index.js:

```import React from "react" //Makes the html elements to properly work, as JSX.```

```import ReactDOM from "react-dom"```

```ReactDOM.render(<h1>Hello world!</h1>, document.getElementById("root")) //(An ID="root" found in index html)```
```//Literally speaking: ReactDOM.render(TO BE RENDERED, WHERE TO)```

``_No two elements can be written separately, must always be wrapped together, for example with a <div> element._``

``# Functional Components``
```import React from "react"```

```import ReactDOM from "react-dom"```

```function MyComponent() {```

  ```return (```

    ```<ol>```

      ```<li>Info1</li>```

      ```<li>Info2</li>```

    ```</ol>```

  ```)```

```}```

`ReactDOM.render(`
  `<MyComponent />, //The function component (MyComponent) goes here instaed of writing the whole code.`
  `document.getElementById("root")`
`)`

Moreover, for a better organization the function component goes in two a separate folder that will include several other components. The components will need to be exported from the component folder like so, `export default MyComponent`. It would always be better to name component files like the components themselves, for example in a CamelCase. And the above code would look like so, after moving the component to the folder.

`import React from "react"`

`import ReactDOM from "react-dom"`

`import MyComponent from "./components/MyInfo"` //Needs importing from the components folder created.

`ReactDOM.render(<MyComponent />, document.getElementById("root"))`

You can keep on creating functional components

 
