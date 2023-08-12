Let's create a react project using `vite`
* It's really fast and the most preferred way of creating project now.
* The create-react-app is dead and no longer used by developers.

## Scaffolding project
<pre>
C:\Documents\git-codes><b>npm create vite@latest</b>
Need to install the following packages:
  create-vite@latest
Ok to proceed? (y) <b>y</b>
√ Project name: ... <b>react_hooks</b>
√ Select a framework: » <b>React</b>
√ Select a variant: » <b>JavaScript</b>

Scaffolding project in C:\Users\biswa\Documents\git-codes\react_hooks...
</pre>

## Setup the project
<pre>
C:\Documents\git-codes><b>cd react_hooks</b>

C:\Documents\git-codes><b>npm install</b>
added 82 packages, and audited 83 packages in 10s

8 packages are looking for funding
  run `npm fund` for details

found 0 vulnerabilities

C:\Documents\git-codes><b> npm run dev</b>
</pre>

## Styling
* Instead of spending more time on styling let's use a library
* Install react bootstrap `npm install react-bootstrap bootstrap`
* Add the below lines to `main.jsx` file in Vite project
<pre>
import '../node_modules/react-bootstrap/dist/react-bootstrap/'
import '../node_modules/bootstrap/dist/css/bootstrap.css'
</pre>

## Plugins
* Use ESLint plugin for hooks `eslint-plugin-react-hooks` 
* It will catch common mistakes and maintain consistency.