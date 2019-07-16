What is routing?

Routing refers to how an application's endpoint (URIs) respond to requests.

Below is a basic representation of a basic route.

var express = require('express')
var app = express()

// respond with "hello world" when a GET request is made to the homepage
app.get('/', function (req, res) {
  res.send('hello world')
})

Below is an allow one to use the all the express methods at once. 

app.all('/secret', function (req, res, next) {
  console.log('Accessing the secret section ...')
  next() // pass control to the next handler
})

Below is a route path that use regular expression: I am wondering when would this be applicable in an application.

app.get(/a/, function (req, res) {
  res.send('/a/')
})

This route path will match anything with an “a” in it.

