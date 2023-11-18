# Welcome to the Backend - index.js

* This wiki page goes together with the index.js file in the backend folder.

* The index.js file is the first file that will run when the server/backend starts.
  * You can start the backend by going to the backend folder in your terminal and executing `npm run dev`.

* What is express?
  * https://www.codecademy.com/article/what-is-express-js
  * https://stackoverflow.com/questions/12616153/what-is-express-js  
  * https://developer.mozilla.org/en-US/docs/Learn/Server-side/Express_Nodejs/Introduction#introducing_express

* What is CORS?
  * https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS

* What is a router?
  * https://developer.mozilla.org/en-US/docs/Learn/Server-side/Express_Nodejs/routes#routes_primer
  * https://expressjs.com/en/guide/routing.html

* What is `express.json()`?
  * https://stackoverflow.com/questions/23259168/what-are-express-json-and-express-urlencoded
  * https://www.educative.io/answers/what-is-the-expressjson-function
  * `express.json()` parses incoming data into a JavaScript object, and then attaches it to the req (request) object under the body property. After this line of code has executed, you can access the data sent in the HTTP request in subsequent middleware or route handlers by using `req.body`.

* How does `app.listen()` work
  * https://stackoverflow.com/questions/70384927/what-does-the-listen-method-in-express-look-like
