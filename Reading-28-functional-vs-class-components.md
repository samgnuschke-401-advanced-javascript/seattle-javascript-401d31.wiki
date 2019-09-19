## functional vs class components

**Components **
* a function which accepts props and returns a React element
* you can also use the ES6 class syntax to write components

**Functional components**
* functional component is just a plain JavaScript function
* accepts props as an argument and returns a React element

**Class component**
* requires you to extend from React.Component
* create a render function which returns a React element
* requires more code but will also give you some benefits

**State**
* Cant use setState in functional component
* called functional stateless components
* if you need state in a component you either need to make a class component or bring state up to the parent and pass it down to the functional component via props