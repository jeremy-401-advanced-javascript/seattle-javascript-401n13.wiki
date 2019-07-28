I found the below code to be interesting. I never seen anyone configure the process to run the server asynchronously. In the below code you will find that the server was configured to run asynchronously. What I would like to know, is what benefit do you get from writing it this way, other than it being none blocking code. But running the server is a one time operation which it wouldn't matter if the code was writing synchronously.

`const express = require('express')
 const bodyParser = require('body-parser')
 const { promisify } = require('util')

 const app = express()
 app.use(bodyParser.json())

 const startServer = async () => {
  const port = process.env.SERVER_PORT || 3000
  await promisify(app.listen).bind(app)(port)
  console.log(`Listening on port ${port}`)
 }

startServer()`