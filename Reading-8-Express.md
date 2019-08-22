### Express
**Express 4.0**
* New Router
* package.json and server.js files needed
* What is Express Router
    * Mini express application without all the bells and whistles of an express application
* express.Router()
* can create multiple express.Router()s and then apply them to our application
    * Can be used for Basic routes, Authenticated routes, and API routes
* router.use() to define middleware
* .param() middleware
    * creates middleware that will run for a certain route parameter
* Use app.route() as a shortcut to the Router to define multiple requests on a route