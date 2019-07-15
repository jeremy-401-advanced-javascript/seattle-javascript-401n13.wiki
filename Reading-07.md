What is Express and why do we use in our applications:

Express is a routing and middleware web framework that has minimal functionality of it own. 
Express application are a series of middleware function calls.

These middleware function calls can perform the following:

* Execute any code.
* Make changes to the request and the response objects.
* End the request-response cycle.
* Call the next middleware function in the stack.

Express can use the following, types of middleware:

* Application-level middleware
* Router-level middleware
* Error-handling middleware
* Built-in middleware
* Third-party middleware

This example shows a middleware function with no mount path. The function is executed every time the app receives a request.

var app = express()

app.use(function (req, res, next) {
  console.log('Time:', Date.now())
  next()
})

Helpful Link to resource:

https://expressjs.com/en/guide/using-middleware.html 


