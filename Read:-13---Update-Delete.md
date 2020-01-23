[Link to reading](https://developer.mozilla.org/en-US/docs/Learn/Forms/Sending_and_retrieving_form_data)

## Client side - sending the the data
* The form element defines how the data will be sent. 
* The action attribute defines **where** the data will be sent. 
_example:
 `<form action="https://example.com">`_ -- this will be sent to an absolute url 

The server then responds, generally handling the data and loading the url that is defined by the action attribute, which causes a new page to load or refresh the existing page depending on the action attribute.   

* The method attribute defines **how** data is sent 
_can be transmitted a number of different ways, but the most common being the GET method and the POST method_

**The GET method** - used by browsers to ask the server to send back a given resource. Browser sends empty body and since the body is empty, the form sent using this method is appended to the URL as a series of name/value pairs. 

**The POST method** - used to talk to the server when asking for a response that takes into account the data provided in the body of the HTTP request. When the  form is submitted the data is included in the request body instead of being appended to the URL 

## Server Side - retrieving the data 
Server will receive a string that will be parsed in order to get the data as a list of key/value pairs.

## A special case: sending files 
* The enctype attribute - lets use specify the value of the Content-Type HTTP header included in the request generated when the form is submitted. _This tells the server what kind of data is being sent_.
To send files you much take 3 extra steps 
1. set the method attribute to post. 
2. set the value of enctype to multipart/form-data 
3. include one or more <input type='file'> controls 
_Example_

`<form method="post" action="https://www.foo.com" enctype="multipart/form-data">`
  `<div>`
    `<label for="file">Choose a file</label>`
    `<input type="file" id="file" name="myFile">`
  `</div>`
  `<div>`
    `<button>Send the file</button>`
  `</div>`
`</form>`

## Security issues 
HTML forms are by far the most common places where attacks can occur due to how the server handles data. 
**Rules to keep in mind to fight these threats**_
* Escape potentially dangerous characters - varies depending on the contact
* Limit the incoming amount of data to allow only whats necessary 
* Sandbox uploaded files - store them on a different server and allow access through a different subdomain or entirely different domain. 


CLASS NOTES: 

updating a tasks: app.put('/update/:task_id', updateTask) ((((using params))))) ----> app.put('/route/param', callback function);

function updateTask(request, response) {
///collect info from the form
         let {data items (aka title, description, etc} = request.body
///update the database
         using SQL 
         let SQL ='UPDATE tablename SET properties=$1,to=$2,be=$3,updated=$4,seperated=$5,by=$6,commas=$7;';
         let safeValues = [properties, we, are, updating];

///redirect to detail page with updated info
         client.query(SQL, safeValues)
           .then( response.redirect(`/tasks/${request.params.task_id}`))
           .catch(err => handleError(err, response));
} 

METHOD OVERRIDE 
Is a library -- add to server.js by const = methodOverride = require('method-override'); npm i -S method-override

add middleware
app.use(methodOverride('_method')); 

In the form you will add after the %> ?_method=PUT" on action=

[class example ](https://github.com/codefellows/seattle-301d55/blob/master/class-13/demo/todo-app/server.js)




