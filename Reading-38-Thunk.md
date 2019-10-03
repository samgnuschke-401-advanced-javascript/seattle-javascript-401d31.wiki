# Thunk

**Thunk Middleware**
* call action creators that return a function instead of an action object
* dispatch regular synchronous actions inside the body of the function once the asynchronous operations have completed
* a function is used to delay the evaluation/calculation of an operation

**instilation**
* npm install redux-thunk

**Usage**
* communicating asynchronously with an external API to retrieve or save data
* easy to dispatch actions that follow the lifecycle of a request
