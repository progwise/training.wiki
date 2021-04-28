# Very basic

https://reactjs.org/docs/hello-world.html

Just try out to run it without any generated code or prepared helpers. 

create my-react-example.html
```
<html>
    <body>
        <script src="https://unpkg.com/react@17/umd/react.development.js" crossorigin></script>
        <script src="https://unpkg.com/react-dom@17/umd/react-dom.development.js" crossorigin></script>

        <div id="root"></div>

        <script>
            let reactElement = React.createElement("h1", null, "Hello, world!");
            ReactDOM.render( reactElement, document.getElementById('root'));
        </script>
    </body>

</html>

```

> ...but no one will work like this in React

# create-react-app

* creates a basic react app with a simple start page
* creates a package.json npm file for you, no ```npm init``` needed
* adds react dependencies (but you could put some stuff into dev-dependencies afterwards)
* use ```npx create-react-app <my-app-name> --template typescript``` to have ready-to-go typescript configuration

https://github.com/facebook/create-react-app

# creating components



# react-router-dom
