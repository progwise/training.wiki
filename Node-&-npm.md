https://docs.npmjs.com/

# node 

node = nodejs is a javascript environment without internet browser like Chrome, Edge, Firefox, Safari

# npm

npm = node package manager to maintain your npm based project/library/app - start with
npm init generates a basic package.json which defines the new package (=app, lib, frontend)
    
```
mkdir exercise
npm init
```

```
{
  "name": "timebook-app-frontend",
  "version": "1.0.0",
  "description": "This will become a React app",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "author": "progwise trainer",
  "license": "MIT"
}
```


You could start with this for any javascript/typescript application but there are starters, e.g. create-react-app which will prepare more.

* npm install <package-name>@latest
  * installs the <package-name> package with the latest version
  * changes the dependencies section of your package.json
  * e.g. ```npm install react@latest``` will change the package.json file and install the react package with its dependencies into node_modules folder
```
{
  "name": "timebook-app-frontend",
  ...
  "dependencies": {
    "react": "^17.0.2"
  }
}
```
* npm install
  * shorter: npm i
  * reads the package.json dependencies
  * downloads and stores the missing dependencies into node_modules folder
  * node_modules folder should be never published into git (.gitignore it!)
* npm install <package-name> --save-dev
  * save it into dev-dependencies section
  * shorter -D instead of --save-dev
  * used for packages that do not be included into production
  * e.g. npm install @types/react --save-dev
```
{
  "name": "timebook-app-frontend",
  "version": "1.0.0",
  "description": "This will become a React app",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "author": "progwise trainer",
  "license": "MIT",
  "dependencies": {
    "react": "^17.0.2"
  },
  "devDependencies": {
    "@types/react": "^17.0.4"
  }
}
```

# npx

npx = npm which can execute scripts directly from the internet - the package you run needs no install before you execute

```
mkdir my-new-app
cd my-new-app
npx create-react-app my-first-app
```
...you just created a new package.json which defines a new npm package which will become your new application